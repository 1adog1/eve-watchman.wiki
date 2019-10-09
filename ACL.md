# ACL
The ACL page is used to control who can configure the relay via the webapp. 

## Search For a Character
In the left column, enter a character and click "Search." You can optionally check the "Strict Search" box to add the "strict" modifier to the ESI search. 

## Add a Character to the ACL
On the card of the character you searched for, check the appropriate boxes and click "Add Character." 

### The Permissions
**Super Admin:** This permission can only be granted from the `config.ini` file. It gives full access to all pages, and allows the management of every configuration and every relay character on the webserver. 

**ACL Control:** Gives the character full control of the ACL page. This is a de-facto Admin permission as anyone with it could easily give themselves the 3 permissions below. 

**Character Controller:** Gives the character access to the Character Manager page. However, to actually manage any characters this permission must be used in conjunction with one of the 2 permissions below. 

**Configure Alliance:** Gives the character access to the Manager page, and allows for the management, creation, and deletion of all relays using characters from the character's alliance. This role can be applied to but will be effectively useless for a character that is not in an alliance.

**Configure Corporation:** Gives the character access to the Manager page, and allows for the management, creation, and deletion of all relays using characters from the character's corporation.

_NOTE: If a character's alliance or corporation changes while they have the "Configure Alliance" or "Configure Corporation" role, they will retain it, but it will be applied to the new alliance or corporation respectively. (ie. A character leaving x-alliance and joining z-alliance will immediately lose access to relays using characters from x-alliance, but gain access to relays using characters to z-alliance.)_

## Remove a Character from the ACL
On the right column, in a character's far-right column, click the "X" button to remove them. 