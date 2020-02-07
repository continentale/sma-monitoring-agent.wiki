## DiskUsage

  * `http://<servername>:10240/api/diskusage`

/diskusage without additional param returns disk space of all fixed drives from a computer.

  * `http://<servername>:10240/api/diskusage?name=C`

in order to query a specific drive (e.g. c:) use the name attribute

**JSON:**

```json
[
  {
    "Name": "C:",
    "FreeSpace": "37644603392",
    "Size": "53317988352"
  },
  {
    "Name": "D:",
    "FreeSpace": "4903669760",
    "Size": "32211202048"
  }
]
```