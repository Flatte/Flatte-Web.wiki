Predefined templates can be used in flatte manifest. So developer do not need to write the same values again and again. We recommend to use template starts with ".", because this template can be mixed with actual data.
```javascript
flatt.settings().predefined = {
  ".true": true,
  ".false": false,
  ".null": null,
  ".timestamp": firebase.database.ServerValue.TIMESTAMP, // returns {".sv" : "timestamp"}
}
```

## Custom Predefined Templates
You can add any type values except javascript classes to your templates as below.
```javascript
flatt.settings().predefined[".string"] = "My string value";
flatt.settings().predefined[".number"] = 123;
flatt.settings().predefined[".float"] = 12.51;
flatt.settings().predefined[".boolean"] = true;
flatt.settings().predefined[".object"] = {"key":"value","foo":"bar"};
flatt.settings().predefined[".array"] = ["banana","cherry","mango","raspbery"];
```

> _You can not add javascript objects like Date() object. Firebase won't store these type of data as object. You should convert to a string or unix time._

## Custom Function Predefined Templates
You can add functions to predefined templates for more complex results.
```javascript
flatt.settings().predefined[".myFunction"] = function(input){
  return (typeof input === "string") ? input : false;
}
```

> _Predefined template functions are not promised. Flatte will not wait for your promises. If function has triggered, you should return value immediately. If you want to use promises see [manifest functions](https://github.com/Flatte/Flatte-Web/wiki/function)_

## Example
Custom auth information
```javascript
flatt.settings().predefined[".auth"] = {
  "uid": firebase.auth().currentUser.uid;
  "displayName": firebase.auth().currentUser.displayName;
  "photoUrl": firebase.auth().currentUser.photoUrl;
}
```