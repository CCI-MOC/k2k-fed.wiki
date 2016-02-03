``` diff

diff --git a/novaclient/v2/shell.py b/novaclient/v2/shell.py
index 7e3a531..0bc2c31 100644
--- a/novaclient/v2/shell.py
+++ b/novaclient/v2/shell.py
@@ -2091,6 +2091,9 @@ def do_volume_delete(cs, args):
     'device', metavar='<device>', default=None, nargs='?',
     help=_('Name of the device e.g. /dev/vdb. '
            'Use "auto" for autoassign (if supported)'))
+@cliutils.arg(
+    '--service-provider', metavar='<service_provider>', default=None, nargs='?',
+    help=_('Name of the service provider e.g. NEU '))
 def do_volume_attach(cs, args):
     """Attach a volume to a server."""
     if args.device == 'auto':
@@ -2098,7 +2101,8 @@ def do_volume_attach(cs, args):
 
     volume = cs.volumes.create_server_volume(_find_server(cs, args.server).id,
                                              args.volume,
-                                             args.device)
+                                             args.device,
+                                             args.service_provider)
     _print_volume(volume)
 
 
diff --git a/novaclient/v2/volumes.py b/novaclient/v2/volumes.py
index 182698f..544623d 100644
--- a/novaclient/v2/volumes.py
+++ b/novaclient/v2/volumes.py
@@ -112,7 +112,8 @@ class VolumeManager(base.ManagerWithFind):
         with self.alternate_service_type('volume'):
             self._delete("/volumes/%s" % base.getid(volume))
 
-    def create_server_volume(self, server_id, volume_id, device):
+    def create_server_volume(self, server_id, volume_id, device,
+                             service_provider=None):
         """
         Attach a volume identified by the volume ID to the given server ID
 
@@ -121,8 +122,14 @@ class VolumeManager(base.ManagerWithFind):
         :param device: The device name
         :rtype: :class:`Volume`
         """
-        body = {'volumeAttachment': {'volumeId': volume_id,
-                                     'device': device}}
+
+        if service_provider is None:
+            body = {'volumeAttachment': {'volumeId': volume_id,
+                                         'device': device}}
+        else:
+            body = {'volumeAttachment': {'volumeId': volume_id,
+                                         'device': device,
+                                         'serviceProvider': service_provider}}
         return self._create("/servers/%s/os-volume_attachments" % server_id,
                             body, "volumeAttachment")
 ```