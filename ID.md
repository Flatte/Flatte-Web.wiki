ID's can be defined in manifest under the _q property of any node. That defines dynamic fields of collections. In each level you can define one ID.

```javascript
{
  node: {
    childs: {
      nodeID: {
        _q:{
          ID: true
        }
      }
    }
  }
}
```

**Available Options**: true / false.

If any node has "ID:true", you can use that node with # (hash tag) in trailing childs.
```javascript
{
  tests: {
    childs: {
      testID: {
        _q: {
          ID: true,
          copy: {
            path: "copyCollection/#testID",
            save: "$",
            delete: null
          }
        },
        childs: {
          thisNodeID: {
            _q:{
              saveValue: "#testID"
            }
          }
        }
      }
    }
  }
}
```

> _**!Important**: You can only use a defined ID in **itselves "\_q"** properties and in **childs**._