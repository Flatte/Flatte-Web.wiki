## flatte.db
returns a firebase.database() object.
```javascript
// flatte call
flatte.db().ref('app').once("value",function(snapShot){});

// firebase call
firebase.database().ref('app').once("value",function(snapShot){});
```

## flatte.dbRef
returns a firebase.database().ref function.
```javascript
// flatte call
flatte.dbRef('app').once("value",function(snapShot){});

// firebase call
firebase.database().ref('app').once("value",function(snapShot){});
```

## flatte.dbTime
returns a firebase server timestamp object.
```javascript
// flatte call
timestamp = flatte.dbTime();

// firebase call
timestamp = firebase.database.ServerValue.TIMESTAMP;
```

## flatte.dbKey
returns a firebase new id.
```javascript
// flatte call
groupID = flatte.dbKey();

// firebase call
groupID = firebase.database().ref().push().key;
```

## flatte.cleanData
returns a clean json object. Removes #(hastag) properties of object.
```javascript
groupData = flatte.cleanData(groupData);
```

## flatte.do
Executes "save/update/delete" actions. You can find detailed information at [flatte.do](https://github.com/Flatte/Flatte-Web/wiki/Flatte-Do)
```javascript
flatte.do([
  {
    ref: "app/contacts/contactID-1",
    data: { firstName: "John", lastName: "Doe" }
  }
]);
```

