## Custom Commands / Scripts:

  `* http://<servername>:10240/api/exec?name=command`

With a custom command it is possible to extend the SMA-MonitoringAgent with custom scripts.

To add a custom script you can edit the agent.ini and add the script:

<code>
[commands]
uptime = scripts\uptime.exe
</code>

**%name%** = executable programm

## the REST-API query:

<code>
http://<servername>:1024/api/exec?name=%name%
</code>

### Example:

<code>
http://<servername>:1024/api/exec?name=uptime
</code>

The programs / scripts in the script folder should return a nagios / icinga compliant output:

  * terminate the program with a proper ExitCode (0 = OK, 1 = Warning, 2 = Critical, 3 = Unknown)
  * Output-Message | performance data

## additial Examples:

#### simple Batch (cmd/bat)

<code>
exit_tester = scripts\exit_code_tester.cmd
</code>

#### VBScript 

<code>
checkrdscals = cscript /nologo scripts\check_rds_cals.vbs
</code>

#### Powershell-Script 

<code>
checkcerts = powershell.exe -File ./scripts\Check-Certificate.ps1
</code>

#### Windows Executable 

<code>
uptime = scripts\uptime.exe
</code>


