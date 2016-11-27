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

Read more about
* [Rule definition](rule definition)