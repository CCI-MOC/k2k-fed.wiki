``` diff
diff --git a/nova/api/openstack/compute/contrib/volumes.py b/nova/api/openstack/compute/contrib/volumes.py
index b0197db..93dc3c9 100644
--- a/nova/api/openstack/compute/contrib/volumes.py
+++ b/nova/api/openstack/compute/contrib/volumes.py
@@ -15,6 +15,7 @@
 
 """The volumes extension."""
 
+from oslo_config import cfg
 from oslo_log import log as logging
 from oslo_utils import strutils
 from oslo_utils import uuidutils
@@ -31,6 +32,12 @@ from nova.i18n import _LI
 from nova import objects
 from nova import volume
 
+CONF = cfg.CONF
+CONF.register_opts([cfg.StrOpt('keystone_authtoken.auth_uri',
+                    required=True,
+                    help="URI for K2K auth")],
+                   group='keystone_authtoken')
+
 LOG = logging.getLogger(__name__)
 authorize = extensions.extension_authorizer('compute', 'volumes')
 
@@ -289,6 +296,7 @@ class VolumeAttachmentController(wsgi.Controller):
             msg = _("volumeId must be specified.")
             raise exc.HTTPBadRequest(explanation=msg)
         device = body['volumeAttachment'].get('device')
+        context.service_provider = body['volumeAttachment'].get('serviceProvider')
 
         self._validate_volume_id(volume_id)
 
@@ -296,7 +304,8 @@ class VolumeAttachmentController(wsgi.Controller):
                     "at %(device)s"),
                   {'volume_id': volume_id,
                    'device': device,
-                   'server_id': server_id},
+                   'server_id': server_id,
+                   'service_provider': context.service_provider},
                   context=context)
 
         instance = common.get_instance(self.compute_api, context, server_id)
@@ -393,7 +402,23 @@ class VolumeAttachmentController(wsgi.Controller):
 
         instance = common.get_instance(self.compute_api, context, server_id)
 
-        volume = self.volume_api.get(context, volume_id)
+        # ADDED
+        from keystoneclient.v3 import client as keystone_v3
+        ksclient = keystone_v3.Client(auth_url=CONF.keystone_authtoken.auth_uri + "/v3",
+                                      token=context.auth_token) # FIXME ugly
+        sp_list = ksclient.service_catalog.catalog[u'service_providers']
+        print sp_list
+        sp_list = [{u'id': None}] + sp_list
+        for sp in sp_list:
+            context.service_provider = sp[u'id']
+            try:
+                volume = self.volume_api.get(context, volume_id)
+            except exception.VolumeNotFound as e:
+                continue
+            else:
+                break
+        else:
+            raise exception.VolumeNotFound(volume_id=volume_id)
 
         bdms = objects.BlockDeviceMappingList.get_by_instance_uuid(
                 context, instance.uuid)
diff --git a/nova/compute/manager.py b/nova/compute/manager.py
index a1296e7..fcc192e 100644
--- a/nova/compute/manager.py
+++ b/nova/compute/manager.py
@@ -4776,8 +4776,11 @@ class ComputeManager(manager.Manager):
     @reverts_task_state
     @wrap_instance_fault
     def attach_volume(self, context, volume_id, mountpoint,
-                      instance, bdm=None):
+                      instance, bdm=None, sp_id=None):
         """Attach a volume to an instance."""
+        if sp_id is not None:
+            context.service_provider = sp_id
+
         if not bdm:
             bdm = objects.BlockDeviceMapping.get_by_volume_id(
                     context, volume_id)
@@ -4858,8 +4861,12 @@ class ComputeManager(manager.Manager):
     @wrap_exception()
     @reverts_task_state
     @wrap_instance_fault
-    def detach_volume(self, context, volume_id, instance):
+    def detach_volume(self, context, volume_id, instance, sp_id=None):
         """Detach a volume from an instance."""
+
+        if sp_id is not None:
+            context.service_provider = sp_id
+
         bdm = objects.BlockDeviceMapping.get_by_volume_id(
                 context, volume_id)
         if CONF.volume_usage_poll_interval > 0:
@@ -6601,13 +6608,13 @@ class _ComputeV4Proxy(object):
         return self.manager.attach_interface(ctxt, instance, network_id,
                                              port_id, requested_ip)
 
-    def attach_volume(self, ctxt, instance, bdm):
+    def attach_volume(self, ctxt, instance, bdm, sp_id=None):
         # NOTE(danms): In 3.x, attach_volume had mountpoint and volume_id
         # parameters, which are gone from 4.x. Provide None for each to
         # the 3.x manager above and remove in Lemming.
         return self.manager.attach_volume(ctxt, None, None,
                                           instance=instance,
-                                          bdm=bdm)
+                                          bdm=bdm, sp_id=sp_id)
 
     def change_instance_metadata(self, ctxt, instance, diff):
         return self.manager.change_instance_metadata(
@@ -6632,10 +6639,10 @@ class _ComputeV4Proxy(object):
     def detach_interface(self, ctxt, instance, port_id):
         return self.manager.detach_interface(ctxt, instance, port_id)
 
-    def detach_volume(self, ctxt, volume_id, instance):
+    def detach_volume(self, ctxt, volume_id, instance, sp_id=None):
         # NOTE(danms): Pass instance by kwarg to help the object_compat
         # decorator, as real RPC dispatch does.
-        return self.manager.detach_volume(ctxt, volume_id, instance=instance)
+        return self.manager.detach_volume(ctxt, volume_id, instance=instance, sp_id=sp_id)
 
     def finish_resize(self, ctxt, disk_info, image, instance,
                       reservations, migration):
diff --git a/nova/compute/rpcapi.py b/nova/compute/rpcapi.py
index c2be3eb..e4a9d08 100644
--- a/nova/compute/rpcapi.py
+++ b/nova/compute/rpcapi.py
@@ -354,7 +354,7 @@ class ComputeAPI(object):
                           instance=instance, network_id=network_id,
                           port_id=port_id, requested_ip=requested_ip)
 
-    def attach_volume(self, ctxt, instance, volume_id, mountpoint, bdm=None):
+    def attach_volume(self, ctxt, instance, volume_id, mountpoint, bdm=None, sp_id=None):
         kw = {'instance': instance, 'bdm': bdm}
         if self.client.can_send_version('4.0'):
             version = '4.0'
@@ -362,6 +362,14 @@ class ComputeAPI(object):
             version = '3.16'
             kw['mountpoint'] = mountpoint
             kw['volume_id'] = volume_id
+
+        try:
+            sp_id = ctxt.service_provider
+        except AttributeError:
+            sp_id = None
+        if sp_id is not None: # ADDED, MAKE SURE TO ACTUALLY FIX THIS API EVENTUALLY
+            kw['sp_id'] = sp_id
+
         cctxt = self.client.prepare(server=_compute_host(None, instance),
                 version=version)
         cctxt.cast(ctxt, 'attach_volume', **kw)
@@ -466,10 +474,20 @@ class ComputeAPI(object):
         else:
             version = '3.0'
             instance = jsonutils.to_primitive(instance)
+
+        try:
+            sp_id = ctxt.service_provider
+        except AttributeError:
+            sp_id = None
+        if sp_id is not None: # ADDED, MAKE SURE TO ACTUALLY FIX THIS API EVENTUALLY
+            kw = {'sp_id': sp_id}
+        else:
+            kw = {}
+
         cctxt = self.client.prepare(server=_compute_host(None, instance),
                 version=version)
         cctxt.cast(ctxt, 'detach_volume',
-                   instance=instance, volume_id=volume_id)
+                   instance=instance, volume_id=volume_id, **kw)
 
     def finish_resize(self, ctxt, instance, migration, image, disk_info,
             host, reservations=None):
diff --git a/nova/volume/cinder.py b/nova/volume/cinder.py
index d581ffe..405a71b 100644
--- a/nova/volume/cinder.py
+++ b/nova/volume/cinder.py
@@ -55,6 +55,9 @@ cinder_opts = [
                 default=True,
                 help='Allow attach between instance and volume in different '
                      'availability zones.'),
+    cfg.StrOpt('auth_uri',
+               required=True,
+               help="URI for K2K auth"),
 ]
 
 CONF = cfg.CONF
@@ -63,7 +66,6 @@ CINDER_OPT_GROUP = 'cinder'
 # cinder_opts options in the DEFAULT group were deprecated in Juno
 CONF.register_opts(cinder_opts, group=CINDER_OPT_GROUP)
 
-
 deprecated = {'timeout': [cfg.DeprecatedOpt('http_timeout',
                                             group=CINDER_OPT_GROUP)],
               'cafile': [cfg.DeprecatedOpt('ca_certificates_file',
@@ -88,6 +90,144 @@ def reset_globals():
     _SESSION = None
 
 
+
+
+# THANKS RODRIGODS
+
+import json
+import os
+
+from keystoneclient import session as ksc_session
+from keystoneclient.auth.identity import v2
+from keystoneclient.auth.identity import v3
+from keystoneclient.v3 import client as keystone_v3
+from keystoneclient import access
+
+
+
+class K2KClient(object):
+    def __init__(self, auth, sp_id, remote_auth_url):
+        self.sp_id = sp_id
+        self.auth = auth
+        self.auth_url = CONF.cinder.auth_uri + "/v3"
+        self.remote_auth_url = remote_auth_url
+
+    def v3_authenticate(self):
+        auth = self.auth #v3.Password(auth_url=self.auth_url,
+                          # username=self.username,
+                          # password=self.password,
+                          # user_domain_id=self.domain_id,
+                          # project_id=self.project_id)
+        self.session = ksc_session.Session(auth=auth, verify=False)
+        self.token = self.session.auth.get_token(self.session)
+
+    def _generate_token_json(self):
+        return {
+            "auth": {
+                "identity": {
+                    "methods": [
+                        "token"
+                    ],
+                    "token": {
+                        "id": self.token
+                    }
+                },
+                "scope": {
+                    "service_provider": {
+                        "id": self.sp_id
+                    }
+                }
+            }
+        }
+
+    def _check_response(self, response):
+        if not response.ok:
+            raise Exception("Something went wrong, %s" % response.__dict__)
+
+    def get_saml2_ecp_assertion(self):
+        token = json.dumps(self._generate_token_json())
+        url = self.auth_url + '/auth/OS-FEDERATION/saml2/ecp'
+        r = self.session.post(url=url, data=token, verify=False)
+        self._check_response(r)
+        self.assertion = str(r.text)
+
+    def _get_sp(self):
+        url = self.auth_url + '/OS-FEDERATION/service_providers/' + self.sp_id
+        r = self.session.get(url=url, verify=False)
+        self._check_response(r)
+        sp = json.loads(r.text)[u'service_provider']
+        return sp
+
+    def _handle_http_302_ecp_redirect(self, response, location, **kwargs):
+        return self.session.get(location, authenticated=False, **kwargs)
+
+    def exchange_assertion(self):
+        """Send assertion to a Keystone SP and get token."""
+        sp = self._get_sp()
+
+        r = self.session.post(
+            sp[u'sp_url'],
+            headers={'Content-Type': 'application/vnd.paos+xml'},
+            data=self.assertion,
+            authenticated=False,
+            redirect=False)
+
+        self._check_response(r)
+
+        r = self._handle_http_302_ecp_redirect(r, sp[u'auth_url'],
+                                               headers={'Content-Type':
+                                               'application/vnd.paos+xml'})
+        self.fed_token_id = r.headers['X-Subject-Token']
+        self.fed_token = r.text
+
+    def list_federated_projects(self):
+        url = self.remote_auth_url + '/OS-FEDERATION/projects'
+        headers = {'x-auth-token': self.fed_token_id}
+        print headers
+        r = self.session.get(url=url, headers=headers, verify=False)
+        print json.loads(str(r.text))
+        self._check_response(r)
+        return json.loads(str(r.text))
+
+    def _get_scoped_token_json(self, project_id):
+        return {
+            "auth": {
+                "identity": {
+                    "methods": [
+                        "token"
+                    ],
+                    "token": {
+                        "id": self.fed_token_id
+                    }
+                },
+                "scope": {
+                    "project": {
+                        "id": project_id
+                    }
+                }
+            }
+        }
+
+    def scope_token(self, project_id):
+        # project_id can be select from the list in the previous step
+        token = json.dumps(self._get_scoped_token_json(project_id))
+        print token
+        url = self.remote_auth_url + '/auth/tokens'
+        headers = {'x-auth-token': self.fed_token_id,
+        'Content-Type': 'application/json'}
+        r = self.session.post(url=url, headers=headers, data=token,
+        verify=False)
+        self._check_response(r)
+        self.r = r
+        self.scoped_token_id = r.headers['X-Subject-Token']
+        self.scoped_token = str(r.text)
+
+
+
+
+
+
+
 def cinderclient(context):
     global _SESSION
     global _V1_ERROR_RAISED
@@ -101,6 +241,45 @@ def cinderclient(context):
     version = None
 
     auth = context.get_auth_plugin()
+    old_auth = auth
+
+    try:
+        sp_id = context.service_provider
+    except AttributeError:
+        sp_id = None
+
+    if sp_id is not None:
+        ksclient = keystone_v3.Client(auth_url=CONF.cinder.auth_uri + "/v3",
+                                      token=context.auth_token) # FIXME ugly
+        sp_list = ksclient.service_catalog.catalog[u'service_providers']
+        for sp in sp_list:
+	    if sp[u'id'] == sp_id:
+               auth_url = sp[u'auth_url'].split('/v3/')[0] + '/v3'
+               break
+        else:
+            raise cinder_exception.UnsupportedVersion("wegfwreg")
+            pass #FIXME error
+
+        # now do K2K to get a token for the other cloud!!!
+        client = K2KClient(auth, sp_id, auth_url)
+        client.v3_authenticate()
+        client.get_saml2_ecp_assertion()
+        client.exchange_assertion()
+        project_list = client.list_federated_projects()
+        project_id = project_list[u'projects'][0][u'id']
+        client.scope_token(project_id=project_id)
+        my_federated_token = client.scoped_token_id
+        print ("scoped to project: %s", project_list[u'projects'][0][u'name'])
+        # (minying) because auth.get_auth_ref() will re-authenticate the token which doesn't have group id info
+        # I define auth.auth_ref which will set _needs_authenticate to false and therefore won't request POST /v3/auth/tokens to SP
+        # note that scoped_auth_ref has to be an access.AccessInfoV3 object
+        client.scoped_token_json = client.r.json()
+        scoped_auth_ref = access.AccessInfoV3(my_federated_token, client.scoped_token_json['token'])
+        auth = v3.Token(auth_url=auth_url,
+                        token=my_federated_token)
+        auth.auth_ref = scoped_auth_ref
+        # we're done?????
+
     service_type, service_name, interface = CONF.cinder.catalog_info.split(':')
 
     service_parameters = {'service_type': service_type,
@@ -112,7 +291,7 @@ def cinderclient(context):
         url = CONF.cinder.endpoint_template % context.to_dict()
         endpoint_override = url
     else:
-        url = _SESSION.get_endpoint(auth, **service_parameters)
+        url = _SESSION.get_endpoint(old_auth, **service_parameters)
 
     # TODO(jamielennox): This should be using proper version discovery from
     # the cinder service rather than just inspecting the URL for certain string
@@ -127,10 +306,12 @@ def cinderclient(context):
         LOG.warn(msg)
         _V1_ERROR_RAISED = True
 
+    # I think it's probably okay to get rid of auth in here
+    # because session.auth is the same thing -minying
     return cinder_client.Client(version,
                                 session=_SESSION,
                                 auth=auth,
-                                endpoint_override=endpoint_override,
+                                #endpoint_override=endpoint_override,
                                 connect_retries=CONF.cinder.http_retries,
                                 **service_parameters)
 ```