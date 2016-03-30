#Custom AE Methods
##FolderItem
####_getAllItems()
app.project.rootFolder._getAllItems(_exceptions,_function)

>**Description**

    Retreive all the items in a folder and his subfolder(s)

>**Parameters**

Parameter | Description | optional |
|:---		 |:---     		|		---: |
--------- | ----------- | -------- |
_exceptions | Array containing the name of the folders to ignore. Ex : ["Solids","TEST","X_PROJECT"] | ✓ |
_operator | Function that you want to execute to each item found. If the _function parameters is not set, this method will return a JSON containing all the items | ✓ |

>**Returns**

    JSON with all the items if the _function parameter is _undefined_
```json
{
typeName{
    itemID : itemObject
    }
}
```

>**Example(s)**

```javascript
//list all the composition in the project
app.project.rootFolder._getAllItems().Composition
```
___

##PropertyGroup
##Property
##FootageItem