"copy" can be defined in manifest under the "_q" property of any node. That creates a copy field to any path. "copy" will be triggered, if data is sent or if "set" option is defined (as "true") while "flatte.do" function called. Otherwise it will never work.

"copy" property is an array. You can add unlimited copies to any node.

```javascript
{
  node: {
    _q:{
      // Simple
      copy: [{
        path: "copy/field/path",
        save: "$",
        delete: ".null"
      }]
    }
  }
}
```
## path
The path of copy collection. You can use parent nodes' ID's with # (hastag).

**Available Options**: String.

## save
The same usage with "[saveValue](https://github.com/Flatte/Flatte-Web/wiki/saveValue)".

## delete
The same usage with "[deleteValue](https://github.com/Flatte/Flatte-Web/wiki/deleteValue)".

## Examples
This example creates/updates/deletes a copy in contacts collection and creates/updates/deletes a copy in contactsList collection as "#customerID = firstName".
```javascript
{
  customers: {
    childs: {
      customerID: {
        _q: {
          ID: true,
          copy: [
            {
              path: "contacts/#customerID",
              save: "$",
              delete: ".doNothing"
            },{
              path: "users/#customerID",
              save: "$",
              delete: null
            }
          ]
        },
        childs: {
          firstName: {
            _q: {
              copy: [
                {
                  path: "customersList/#customerID",
                  save: "$",
                  delete: ".null"
                }
              ]
            }
          }
        }
      }
    }
  }
}
```