MRE operates from rules and you can have as many rules as you like in this framework for as many object types as you like. All rules should be written in valid XML and are contained in a FIM.MRE.xml file. The rules file can contain as many rules as needed for the configuration.

The structure of a FIM.MRE.xml rules file should look like this -

```xml
<?xml version="1.0" encoding="utf-8"?>
<RulesFile>
  <Rules>
    <Rule>...</Rule>
    <Rule>...</Rule>
    <Rule>...</Rule>
    <Rule>...</Rule>
  </Rules>
</RulesFile>
```

If you change the rules, the FIM Synchronization Service should be restarted for the new rules files to be picked up.

## A rule
Each rule define an action that may be taken when a metaverse object is 'touched' or changed. You can have as many rules as you like in this framework for as many object types as you like. 

A rule consists of the following –
* A name and description
* Whether or not it is enabled
* A source (metaverse object) and target object (connector space object)
* The name of the Management Agent being targeted
* Action (provision, deprovisioning or rename)
* Helpers
* Conditions and subconditions for action
* Initial flows – if any

Each rule is contained between the tags <Rule> and </Rule> and within this tag the following elements are required / allowed -
* _Name_ element: Contains a descriptive name for the rule. Required. 
* _Description_ element: Contains a more elaborate description of what the rule does. Not required.
* _ReferenceId_ element: A unique value for rule lookups used for reprovisioning. Not required (_reserved for future use_).
* _TargetManagementAgentName_ element: The name of the Management Agent (MA) that is targeted by the rule.
** The name must match the name of the MA as seen in the FIM Synchronization Service Manager.  
* _Enabled_ element: This allow for a rule to be enabled or disabled selectivily without disabling provisioning for all rules as you would normally do in FIM. If set to false, the rule is not processed.
** Allowed value(s) are 'true' or 'false' (case-sensitive)  
* _SourceObject_ element: This is the class of the metaverse object that this rule pertains to, e.g. person or group 
* _TargetObject_ element: This is the class of the connector space object that this rule pertains to, e.g. user, group, computer. If this is a provisioning rule, this is also the class that would be provisioned to the connector space if conditions are met. 
* _TargetObjectAdditionalClasses_ element: An optional element that allows you to define additional object classes to add to the new connector space object if supported by the target directory (LDAP servers for example). This can be a static, comma separated list of additional class names, a metaverse attribute containing the classes to add (in the format of #mv:additionalObjectClassesAttributeName#).
* _[Action|Action element]_ element: This is the action that MRE should perform against the objects in the connector space if the conditions are met. See details for supported actions
* _[Helpers](Helpers)_: Allows you to add rule instance helpers
* _ConditionalRename_ element: Allows you to specify rename action and conditions (more below)
* _Conditions_ element: Allows you to specify conditions for for rule action to take place
* _InitialFlows_ element: Allows you to specify flow-once values for provisioning actions.