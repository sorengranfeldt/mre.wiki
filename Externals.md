_Supported as of version 1.2.5.0_

MRE offers a lot of flexibility in defining rules. However, sometimes you may need a little extra flexibility or even have a need to reuse old code together with MRE.

You can define rules that make calls to one or more other extensions based on the IMVSynchronization interface. By definining Externals in your rule files, you can reference other DLL's and have them be called be a MRE rule.

To define one or more reference to DLL's that MRE can call, you add a section '<Externals>' to one of your rule files like below. And in that section, you add one or more '<External>' section

```xml
<Externals>
  <External>
    <ReferenceId>LegacyProvisionCode</ReferenceId>
    <Type>Provision</Type>
    <Filename>mvextensionlegacy.dll</Filename>
  </External>
  <External>
    <ReferenceId>LegacyDeleteCode</ReferenceId>
    <Type>ShouldDeleteFromMV</Type>
    <Filename>mvextensionlegacy.dll</Filename>
  </External>
</Externals>
```
Each External element must have the following elements 

* _ReferenceId_ - a unique ID that will used as a reference from a [Rule](Rule) to refer back to the external information. The ReferenceId must be unique across all externals.
* _Type_ - a type describing what type of entrypoint in the external DLL that is to be called. The value can be either 'Provision' or 'ShouldDeleteFromMV' (ShouldDeleteFromMV is not supported currently, but reserved for future use).
* _Filename_ - The path to the external DLL that will be loaded and used for a references to that external. You can specify a full path or just the filename. If no full path is specified, then the FIM/MIM extensions folder will be assumed as location.