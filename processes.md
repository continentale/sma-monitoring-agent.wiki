## process list:

  `* http://<servername>:10240/api/processlist`

Returns all running processes from the server

```json
[
  {
    "Name": "System Idle Process",
    "Caption": "System Idle Process"
  },
  {
    "Name": "System",
    "Caption": "System"
  },
  {
    "Name": "smss.exe",
    "Caption": "smss.exe"
  },
  {
    "Name": "csrss.exe",
    "Caption": "csrss.exe"
  },
  {
    "Name": "csrss.exe",
    "Caption": "csrss.exe"
  },
  {
    "Name": "wininit.exe",
    "Caption": "wininit.exe"
  },
  {
    "Name": "winlogon.exe",
    "Caption": "winlogon.exe"
  },
  {
    "Name": "services.exe",
    "Caption": "services.exe"
  },
  {
    "Name": "lsass.exe",
    "Caption": "lsass.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "LogonUI.exe",
    "Caption": "LogonUI.exe"
  },
  {
    "Name": "dwm.exe",
    "Caption": "dwm.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "spoolsv.exe",
    "Caption": "spoolsv.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "inetinfo.exe",
    "Caption": "inetinfo.exe"
  },
  {
    "Name": "mysqld.exe",
    "Caption": "mysqld.exe"
  },
  {
    "Name": "taskeng.exe",
    "Caption": "taskeng.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "VGAuthService.exe",
    "Caption": "VGAuthService.exe"
  },
  {
    "Name": "vmtoolsd.exe",
    "Caption": "vmtoolsd.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "svchost.exe",
    "Caption": "svchost.exe"
  },
  {
    "Name": "msdtc.exe",
    "Caption": "msdtc.exe"
  },
  {
    "Name": "WmiPrvSE.exe",
    "Caption": "WmiPrvSE.exe"
  },
  {
    "Name": "WmiPrvSE.exe",
    "Caption": "WmiPrvSE.exe"
  },
  {
    "Name": "WmiPrvSE.exe",
    "Caption": "WmiPrvSE.exe"
  },
  {
    "Name": "nscp.exe",
    "Caption": "nscp.exe"
  },
  {
    "Name": "plasrv.exe",
    "Caption": "plasrv.exe"
  },
  {
    "Name": "sma-monitoringagent.exe",
    "Caption": "sma-monitoringagent.exe"
  },
  {
    "Name": "csrss.exe",
    "Caption": "csrss.exe"
  },
  {
    "Name": "winlogon.exe",
    "Caption": "winlogon.exe"
  },
  {
    "Name": "dwm.exe",
    "Caption": "dwm.exe"
  },
  {
    "Name": "taskhostex.exe",
    "Caption": "taskhostex.exe"
  },
  {
    "Name": "rdpclip.exe",
    "Caption": "rdpclip.exe"
  },
  {
    "Name": "explorer.exe",
    "Caption": "explorer.exe"
  },
  {
    "Name": "vmtoolsd.exe",
    "Caption": "vmtoolsd.exe"
  },
  {
    "Name": "cmd.exe",
    "Caption": "cmd.exe"
  },
  {
    "Name": "conhost.exe",
    "Caption": "conhost.exe"
  },
  {
    "Name": "cmd.exe",
    "Caption": "cmd.exe"
  },
  {
    "Name": "conhost.exe",
    "Caption": "conhost.exe"
  },
  {
    "Name": "w3wp.exe",
    "Caption": "w3wp.exe"
  },
  {
    "Name": "php-cgi.exe",
    "Caption": "php-cgi.exe"
  },
  {
    "Name": "WmiApSrv.exe",
    "Caption": "WmiApSrv.exe"
  }
]
```


***

 ` * http://<servername>:10240/api/processlist?name=winlogon`

returns an empty JSON string, if no process is found. With the additional name attribute you can filter for specific processes

**Wilcard usage:** winlogo, winlogon.exe or winlogon is possible to identify the winlogon.exe process.

```json
[
  {
    "Name": "winlogon.exe",
    "Caption": "winlogon.exe"
  },
  {
    "Name": "winlogon.exe",
    "Caption": "winlogon.exe"
  }
]
```