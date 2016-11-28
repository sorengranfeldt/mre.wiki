This is the action that MRE should perform against the objects in the connector space if the conditions for the [rule](rule) are met.

Allowed values are -
* Provision - try to create a new connector space object
* Deprovision - try to deprovision an existing connector space object
* DeprovisionAll - try to deprovision connector space object in all connected MA's
* Rename - try to rename DN of an existing connector space

> *IMPORTANT* - this text value is case-sensitive. Support for lowercase action keywords is still included, but will be removed in future version, so consider changing your rules to use NOT use lowercase.