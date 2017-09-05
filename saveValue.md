"saveValue" can be defined in manifest under the "_q" property of any node. That defines the value of actual node. "saveValue" will be triggered, if data is sent. Otherwise it will never work.

```javascript
{
  node: {
    _q:{
      // Simple
      saveValue: "$"
      // Using Filter
      saveValue: {"filter":"uppercase","params":""}
    }
  }
}
```

**Available Options**: "$" (Means Income Data) / ".doNothing" / filters / JS variable types / predefined templates.

**Available filters**:
* uppercase
```javascript
{ filter : "uppercase" }
```
* lowercase
```javascript
{ filter : "lowercase" }
```
* currency
```javascript
{ filter : "currency", params : "$,3" //params: "symbol, fractionSize" }
```
* date
```javascript
{ filter : "date", params : "'yyyy-MM-dd HH:mm:ss Z','+0430'" //params: "format, timezone" }
```
* limitTo
```javascript
{ filter : "limitTo", params : "3,0" //params: "limit, begin" }
// ! Works with only strings. This examle returns first 3 character of incoming value.
```
* number
```javascript
{ filter : "number", params : "3" //params: "fractionSize" }
```

> _Filters can only be applied on incoming data._

## Examples
```javascript
{
  tests: {
    childs: {
      testID: {
        _q: {
          ID: true
        },
        childs: {
          id: {
            _q: {
              // ID of self node or parent nodes.
              // This line is for demonstration. If "#testID/id" field is not sent, saveValue will not be triggered.
              saveValue: "#testID"
            },
          }
          firstName: {
            _q: {
              // Income data
              saveValue: "$"
    
              // Whatever data is sent flatte will not do anything about that field. Discards sent data.
              saveValue: ".doNothing"

              // Filter incoming value.
              saveValue: {filter:"lowercase"}

              // Discard incoming data and set as defined
              saveValue: null / true / false / "a string" / {"an":"object"} / ["an","array"]

              // Predefined
              saveValue: ".timestamp" / ".myFunction('213')"
            },
          }
        }
      }
    }
  }
}
```

> _**!Important**: Predefined function is not supported to recieve incoming data for now. You can pass constants as written in brackets_