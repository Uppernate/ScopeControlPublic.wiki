## ⚠️ All of the actions below are related to the _Storage_ functionality!
Read about Storages here. See the [[full list of actions here|Actions]].

⚠️ All actions below have "ID" and "Name" versions. This just means that you can refer to a particular storage slot with an integer or a string. There are no limits to what integer you can use, unicode characters are allowed and string length is theoretically unlimited although using longer strings will slow the actions down.

## Clear
Parameters: `Storage ID/Name`  
Remove all objects currently residing at the given ID/name.

## Copy to another storage
Parameters: `Storage ID/Name to copy from`, `Storage ID/Name to copy to`  
All objects from the first given storage are added into the second. No other objects are removed from the second storage.

## Loop through objects
Parameters: `Storage ID/Name`, `Name of the for each loop to call`  
Start a storage for each loop, iterating through all objects found in the given storage. This calls the Storages> On each object in storage>Any/ID/Name condition (not the built-in for each condition).  
* ⚠️ Take caution when placing other actions in the same event as this action, as it may break selection just like "Start fast loop" action would.

## Add all objects of type
Parameters: `Storage ID/Name`, `Object type to add into storage`  
Add all currently existing objects of a certain type, which may be a qualifier, to the given storage. Note that at least one object needs to be selected for this to work.

## Remove all objects of type
Parameters: `Storage ID/Name`, `Object type to remove from storage`  
Remove all currently existing objects of a certain type, which may be a qualifier, from the given storage. Note that at least one object needs to be selected for this to work.

## Add selected objects
Parameters: `Storage ID/Name`, `Object type to add into storage`  
Add currently _selected_ objects of a certain type, which may be a qualifier, to the given storage. 

## Remove selected objects
Parameters: `Storage ID/Name`, `Object type to remove from storage`  
Remove currently _selected_ objects of a certain type, which may be a qualifier, from the given storage. 

## Filter storage by selection
Parameters: `Storage ID/Name`, `Object type to remove from storage`  
The inverse of the remove action: any objects in the given storage currently not selected will be removed.

## Add object by fixed value
Parameters: `Storage ID/Name`, `Object's fixed value`  
Add a single object to the given storage by its fixed value. An object will only be added if the fixed value is valid.

## Remove object by fixed value
Parameters: `Storage ID/Name`, `Object's fixed value`  
Remove a single object from the given storage that matches the fixed value. 