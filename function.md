"function" can be defined in manifest under the "_q" property of any node. That property allows you to write your own function over data. "copy" will be triggered, if data is sent or if "set" option is defined (as "true" or "permanent") while "flatte.do" function called. Otherwise it will never work.

```javascript
{
  node: {
    _q:{
      // Simple
      function: function (flatte, $q, $ref, $data, $path, $action, $manifestPath) {
        return $q(function (resolve, reject) {
          var res = {};

          res["path/to/your/field"] = "value of your result".

          if (true) resolve(res) else reject({code:"ErrorCode",message:"Error message that defines occurancy."})
        });
      }
    }
  }
}
```

"function" should be covered with promise. Result should be an object with no childs, Like;
```javascript
var res {
  "contacts/#contactID/functionTest1": true,
  "contacts/#contactID/functionTest2": true,
  "contacts/#contactID/functionTest3": true,
}
```

## Examples
This example checks for age and appends a maturity field in the collection.
```javascript
{
  customers: {
    childs: {
      customerID: {
        _q: {
          ID: true,
        },
        childs: {
          age: {
            _q: {
              function: function (flatte, $q, $ref, $data, $path, $action, $manifestPath) {
                return $q(function (resolve, reject) {
                  var res = {}, maturity;

                  if (typeof $data !== "number") {
                    // If function reject flatte.do action will be breaked and won't resume save to database.
                    // It will return error to user.
                    reject({
                      code:"InvalidAge",
                      message:"Age is not a valid number."
                    });
                    return false;
                  }

                  maturity = ($data <= 2) ? "Baby" : 
                               ($data <= 12) ? "Child" :
                               ($data <= 25) ? "Youth" :
                               ($data <= 55) ? "Adult" :
                               "Elderly";


                  res[ref + "/maturity"] = maturity;
                  resolve(res);
                });
              }
            }
          }
        }
      }
    }
  }
}
```

![function](https://github.com/Flatte/Flatte-Web/blob/master/wiki/assets/function.gif?raw=true)