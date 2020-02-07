## Windows Services: 

  `* http://<servername>:10240/api/services`

Returns all services which should be running due to the "autostart" attribute.

**JSON**
```json
[
  {
    "Caption": "Anwendungshost-Hilfsdienst",
    "Name": "AppHostSvc",
    "State": "Running"
  },
  {
    "Caption": "Basisfiltermodul",
    "Name": "BFE",
    "State": "Running"
  },
  {
    "Caption": "Infrastrukturdienst für Hintergrundaufgaben",
    "Name": "BrokerInfrastructure",
    "State": "Running"
  },
  {
    "Caption": "Kryptografiedienste",
    "Name": "CryptSvc",
    "State": "Running"
  },
  {
    "Caption": "DCOM-Server-Prozessstart",
    "Name": "DcomLaunch",
    "State": "Running"
  },
  {
    "Caption": "DHCP-Client",
    "Name": "Dhcp",
    "State": "Running"
  },
  {
    "Caption": "Diagnostics Tracking Service",
    "Name": "DiagTrack",
    "State": "Running"
  },
  {
    "Caption": "DNS-Client",
    "Name": "Dnscache",
    "State": "Running"
  },
  {
    "Caption": "Diagnoserichtliniendienst",
    "Name": "DPS",
    "State": "Running"
  },
  {
    "Caption": "Windows-Ereignisprotokoll",
    "Name": "EventLog",
    "State": "Running"
  },
  {
    "Caption": "COM+-Ereignissystem",
    "Name": "EventSystem",
    "State": "Running"
  },
  {
    "Caption": "Windows-Dienst für Schriftartencache",
    "Name": "FontCache",
    "State": "Running"
  },
  {
    "Caption": "Microsoft-FTP-Dienst",
    "Name": "ftpsvc",
    "State": "Running"
  },
  {
    "Caption": "Gruppenrichtlinienclient",
    "Name": "gpsvc",
    "State": "Running"
  },
  {
    "Caption": "IIS-Verwaltungsdienst",
    "Name": "IISADMIN",
    "State": "Running"
  },
  {
    "Caption": "IKE- und AuthIP IPsec-Schlüsselerstellungsmodule",
    "Name": "IKEEXT",
    "State": "Running"
  },
  {
    "Caption": "IP-Hilfsdienst",
    "Name": "iphlpsvc",
    "State": "Running"
  },
  {
    "Caption": "Server",
    "Name": "LanmanServer",
    "State": "Running"
  },
  {
    "Caption": "Arbeitsstationsdienst",
    "Name": "LanmanWorkstation",
    "State": "Running"
  },
  {
    "Caption": "TCP/IP-NetBIOS-Hilfsdienst",
    "Name": "lmhosts",
    "State": "Running"
  },
  {
    "Caption": "Lokaler Sitzungs-Manager",
    "Name": "LSM",
    "State": "Running"
  },
  {
    "Caption": "MariaDB",
    "Name": "MariaDB",
    "State": "Running"
  },
  {
    "Caption": "Windows-Firewall",
    "Name": "MpsSvc",
    "State": "Running"
  },
  {
    "Caption": "Distributed Transaction Coordinator",
    "Name": "MSDTC",
    "State": "Running"
  },
  {
    "Caption": "Anmeldedienst",
    "Name": "Netlogon",
    "State": "Running"
  },
  {
    "Caption": "NLA (Network Location Awareness)",
    "Name": "NlaSvc",
    "State": "Running"
  },
  {
    "Caption": "NSClient++ (x64)",
    "Name": "nscp",
    "State": "Running"
  },
  {
    "Caption": "Netzwerkspeicher-Schnittstellendienst",
    "Name": "nsi",
    "State": "Running"
  },
  {
    "Caption": "Stromversorgung",
    "Name": "Power",
    "State": "Running"
  },
  {
    "Caption": "Benutzerprofildienst",
    "Name": "ProfSvc",
    "State": "Running"
  },
  {
    "Caption": "Remoteregistrierung",
    "Name": "RemoteRegistry",
    "State": "Stopped"
  },
  {
    "Caption": "RPC-Endpunktzuordnung",
    "Name": "RpcEptMapper",
    "State": "Running"
  },
  {
    "Caption": "Remoteprozeduraufruf (RPC)",
    "Name": "RpcSs",
    "State": "Running"
  },
  {
    "Caption": "Sicherheitskonto-Manager",
    "Name": "SamSs",
    "State": "Running"
  },
  {
    "Caption": "Aufgabenplanung",
    "Name": "Schedule",
    "State": "Running"
  },
  {
    "Caption": "Benachrichtigungsdienst für Systemereignisse",
    "Name": "SENS",
    "State": "Running"
  },
  {
    "Caption": "Shellhardwareerkennung",
    "Name": "ShellHWDetection",
    "State": "Running"
  },
  {
    "Caption": "Druckwarteschlange",
    "Name": "Spooler",
    "State": "Running"
  },
  {
    "Caption": "Software Protection",
    "Name": "sppsvc",
    "State": "Stopped"
  },
  {
    "Caption": "Systemereignissebroker",
    "Name": "SystemEventsBroker",
    "State": "Running"
  },
  {
    "Caption": "Designs",
    "Name": "Themes",
    "State": "Running"
  },
  {
    "Caption": "Überwachung verteilter Verknüpfungen (Client)",
    "Name": "TrkWks",
    "State": "Running"
  },
  {
    "Caption": "Dienst für die Benutzerzugriffsprotokollierung",
    "Name": "UALSVC",
    "State": "Running"
  },
  {
    "Caption": "VMware Alias Manager and Ticket Service",
    "Name": "VGAuthService",
    "State": "Running"
  },
  {
    "Caption": "VMware Tools",
    "Name": "VMTools",
    "State": "Running"
  },
  {
    "Caption": "WWW-Publishingdienst",
    "Name": "W3SVC",
    "State": "Running"
  },
  {
    "Caption": "Windows-Verbindungs-Manager",
    "Name": "Wcmsvc",
    "State": "Running"
  },
  {
    "Caption": "Windows-Verwaltungsinstrumentation",
    "Name": "Winmgmt",
    "State": "Running"
  },
  {
    "Caption": "Windows-Remoteverwaltung (WS-Verwaltung)",
    "Name": "WinRM",
    "State": "Running"
  },
  {
    "Caption": "SMA-Monitoring-Agent",
    "Name": "smamonitoringagent",
    "State": "Running"
  }
]
```


  `* http://<servername>:10240/api/services?name=Spooler`

With the addional name attribute it is possible to query a specific service.

**JSON**
```json
[
  {
    "Caption": "Druckwarteschlange",
    "Name": "Spooler",
    "State": "Running"
  }
]
```
