> _Flatte Manifest is a database modeling and management structure for NOSql (firebase) databases. This manifest is allows developer to change, edit remove record data and add relationships between data nodes._

In manifest, every node has "_q" and "childs" properties.
```javascript
flatt.settings().manifest = {
  "foo":{
    "_q":{},      // define action specifications of this node. (ID, saveValue, deleteValue, copy, externalEffect, function)
    "childs":{    // contains children of "foo" node
      "bar":{"_q":{},"childs":{}},
      "baz":{"_q":{},"childs":{}}
    }
  }
}
```

## _q
Contains node's own options. these can be:
* [ID](https://github.com/Flatte/Flatte-Web/wiki/ID): Defines node as an ID. Accepts every sent key as this node.
* [saveValue](https://github.com/Flatte/Flatte-Web/wiki/saveValue): Defines nodes value.
* [deleteValue](https://github.com/Flatte/Flatte-Web/wiki/deleteValue): Defines nodes value when sent _null_.
* [copy](https://github.com/Flatte/Flatte-Web/wiki/copy): Creates relationships with other collections.
* [externalEffect](https://github.com/Flatte/Flatte-Web/wiki/externalEffect): Search for a condition in other collections and makes some actions as defined.
* [function](https://github.com/Flatte/Flatte-Web/wiki/function): This property allows you to append your custom function to this node.

> _Under "\_q" properties you can use predefined templates as values. You can check how to create custom predefined template at [Understanding Predefined](https://github.com/Flatte/Flatte-Web/wiki/Understanding-Predefined-Templates) page._

## childs
Every child nodes will be stored in this property.

## Example
This manifest makes customer firstName uppercase and makes a copy customer firstName (as sent case) under contact collection.
```json
{
  "customers": {
    "childs": {
      "customerID": {
        "_q": {
          "ID": true
        },
        "childs": {
          "firstName": {
            "_q": {
              "saveValue": {"filter": "uppercase"},
              "deleteValue": ".null",
              "copy":[{"saveValue": "$","deleteValue": "null","path": "/contact/#customerID/firstName"}]
            }
          }
        }
      }
    }
  }
}
```
##### Results
| Incoming data                                    | Recorded data                                    |
|--------------------------------------------------|--------------------------------------------------|
| customer/-KrvGZuVwqwerty/firstName:"Elon"         | customer/-KrvGZuVwqwerty/firstName:"**ELON**"     |
| customer/-KrvGZuVwqwerty/lastName:"Musk"         | customer/-KrvGZuVwqwerty/lastName:"Musk"         |
| customer/-KrvGZuVwqwerty/twitter:"@elonmusk"     | customer/-KrvGZuVwqwerty/twitter:"@elonmusk"     |
|                                                  | **contact/-KrvGZuVwqwerty/firsName:"Elon"**      |
