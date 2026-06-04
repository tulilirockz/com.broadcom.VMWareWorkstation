# VMWare Workstation flatpak

Unofficial attempt to package VMWare Workstation as a flatpak

### Status

Currently builds fine, but fails when `appLoader` tries to find `libdir`, a little bit before the GUI actually starts.


```
[📦 com.broadcom.VMWareWorkstation ~]$ vmware
[AppLoader] libdir is not initialized, cannot launch program.
```

```
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Log for appLoader pid=7 version=26.0.0 build=25388281 option=Release
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] The host is x86_64.
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Host codepage=UTF-8 encoding=UTF-8
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Host is Linux 7.1.0-0.rc5.260529g8fde5d1d47f6.38.fc45.x86_64 Freedesktop SDK 25.08 (Flatpak runtime) 25.08 Freedesktop SDK 25.08 (Flatpak runtime)
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Host offset from UTC is -03:00.
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Invocation: "/app/lib/vmware/bin/vmware-modconfig
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  --launcher=/app/bin/vmware-modconfig
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  --appname=VMware
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  Workstation
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  --icon=vmware-workstation
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] "
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Calling: "/app/lib/vmware/bin/vmware-modconfig
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  --launcher=/app/bin/vmware-modconfig
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  --appname=VMware
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  Workstation
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"]  --icon=vmware-workstation
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] "
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] VMDEVEL not set.
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Using configuration file: /etc/vmware/config
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] DictionaryLoad: Cannot open file "/etc/vmware/config": No such file or directory.
2026-06-04T19:41:40.726Z -ERROR vmware-modconfig 7 [ws@4413 threadName="appLoader"] Unable to load configuration file.
2026-06-04T19:41:40.726Z -INFO vmware-modconfig 7 [ws@4413 threadName="appLoader"] Use library directory: (null)
2026-06-04T19:41:40.726Z -ERROR vmware-modconfig 7 [ws@4413 threadName="appLoader"] libdir is not initialized.
```

