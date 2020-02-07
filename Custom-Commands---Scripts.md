## Custom Commands / Scripts:

  `* http://<servername>:10240/api/exec?name=command`

With a custom command it is possible to extend the SMA-MonitoringAgent with custom scripts.

To add a custom script you can edit the agent.ini and add the script:

```ini
[commands]
uptime = scripts\uptime.exe
```

**%name%** = executable programm

## the REST-API query:

```bash
http://<servername>:1024/api/exec?name=%name%
```

### Example:

```bash
http://<servername>:1024/api/exec?name=uptime
```

The programs / scripts in the script folder should return a nagios / icinga compliant output:

  * terminate the program with a proper ExitCode (0 = OK, 1 = Warning, 2 = Critical, 3 = Unknown)
  * Output-Message | performance data

## additial Examples:

#### simple Batch (cmd/bat)

```ini
exit_tester = scripts\exit_code_tester.cmd
```

#### VBScript 

```ini
checkrdscals = cscript /nologo scripts\check_rds_cals.vbs
```

#### Powershell-Script 

```ini
checkcerts = powershell.exe -File ./scripts\Check-Certificate.ps1
```

#### Windows Executable 

```ini
uptime = scripts\uptime.exe
```

## Pass arguments to the Scripts

You can pass arguments to the script when you create a new section in the ini file which are named like the key in the command section. 

For example:

```ini
[exit_command_tester]
DATE = DATE
JSON = JSON
temporary = temporary
VAR = User Specific StringValue
```

Here you can define your variables which are store in the memory. 
* You can pass the last argument as a timestamp when you specifiy a DATE value
* You can specifiy a JSON string (all fields have to be string) where you can access the whole string or just fields from it when your check
  give you a json string back in following form {{"myJsonField": "myJsonValue"}}
* You can access a json field from your check when you name your argument and your key the same
* For the rest you have the option to choose name and key like you want

A URL example is the following:

http://sma-win01:10240/api/exec?name=exit_tester_dominik&args=1&args=2&args=3&args=$DATE$&args=$JSON$&args=$temporary$&variables=true

The variables parameter is necessary to store values in the memory. If you only take values from the file you don't need specify this field.