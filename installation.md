MRE consist of just two files that needs to be present on the Synchronization Server.

* _FIM.MRE.dll_ - This is the provisioning engine DLL file that performs the actual provisioning. This file must exist in the default Extensions directory of the FIM installation. This is also the file that should be set in Synchronization Service Manager as the Metaverse Rules Extension. Some implementations of FIM make use of Metaverse Router. This is supported with MRE.

* _Rule files (XML files) - These files contain your [rules](rules) and their filename must end with the name ‘.FIM.MRE.xml’. These files contains the provisioning and deprovisioning rules and you can have as many rule files as need. Template files are included in the Sample folder of the kit.

> *IMPORTANT*_ - This kit requires an eventlog source named 'FIM Metaverse Rules Extension' in the Application log on the FIM Synchronization Server. If the service account has enough permissions to create the log, i.e. local administrator rights, you do not need to do anything. But if you prefer to keep the service accounts permissions to a minimum, you should create the event log source prior to using the FIM.MRE.dll.

This PowerShell command creates the required event log and event source on FIM Synchronization Service computer (requires PowerShell 3.0 or higher and must run with administrative privileges) -

```Powershell
New-EventLog -Source "FIM Metaverse Rules Extension" -LogName Application
```

Then, to start using the this kit, all you have to do is copy the FIM.MRE.dll to the extensions folder on the FIM Synchronization Server. The Extensions folder is typically C:\Program Files\Microsoft Forefront Identity Manager\2010\Synchronization Service.

* Copy FIM.MRE.dll to this directory
* Edit the *.FIM.MRE.xml files to create [the rules] that fit your installation and places the files in the Extensions folder as well (you can specify an [alternative path|alternative rule path] for the rule files)
* Enable provisioning under Tools -> Options in the menu of the FIM Synchronization Service Manager (see screenshot below)
** Select "Enable metaverse rules extension" and click 'Browse' and select 'FIM.MRE.dll' as the rules extension
** Select "Enable Provisioning Rules Extension" to put FIM.MRE.dll into action
* Off you go - do some synchronization and see your rules come into play

> _NOTE_ - if you edit the rules files *.FIM.MRE.xml, you should restart the FIM Synchronization Service to make sure the framework picks up the latest rule files. 

To restart the service, use this PowerShell command line on the FIM Synchronization Server -

```Powershell
Get-Service FIMSync* | Restart-Service
```