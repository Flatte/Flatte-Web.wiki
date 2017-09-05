Executes "save/update/delete" actions.
```javascript
flatte.do([
  {
    ref: "path/to/your/referance",
    data: { "save": "object" },
    set: false
  }
]);
```

## ref
Referance path of your action. Manifest will be affected from this path.

**Available Options**: string

## data
Your data to save or delete. If you write "delete" as string. Flatte will read the referance path from database and starts a delete action.
```javascript
flatte.do([
  {
    ref: "customers/customerID-1",

    // Save Action.
    data: { "firstName": "John", "lastName": "Doe" },

    // Save Action. Some deletions within save object.
    data: { "firstName": "John", "lastName": "Doe", "age": null, "genre": null },

    // Delete Action.
    data: "delete",

    set: false
  }
]);
```

**Available Options**: object / "delete"

## set
This option allows developer to replace the whole data inside db with sent data. "set" can get there values;

* **false** : No data will be deleted from database. Only incoming data will be overwritten.
* **true** : All database data will be included with a delete flag. Defined delete properties in the manifest will be processed (if not defined, it will be set as "null") and new data will be saved.
* **"permanent"** : All database data will be set as "null" including copies. Manifest delete properties will not work. Except externalEffect. (External collections could be managed from an other node. So you have to define delete property as "null" in "externalEffect"). And saves incoming data.

```javascript
flatte.do([
  {
    ref: "customers/customerID-1",
    data: { "firstName": "John", "lastName": "Doe" },

    // Append above data to db.
    set: false

    // Save above data to db and execute delete to allready stored db data whiches are defined in manifest.
    set: true

    // Save above data to db. Set null all other data in the database.
    set: "permanent"
  }
]);
```

**Available Options**: false / true / "permanent"

## Examples
If we have a database like;
```json
{
  "customers": {
    "customerID-1": {
      "uid": "AYhGlquQYfOspZKxMb8w3TNTDYT2"
    }
  }
}
```

#### Example 1
This will append "firstName" and "lastName" to "customerID-1"
```javascript
flatte.do([
  {
    ref: "customers/customerID-1",
    data: { "firstName": "John", "lastName": "Doe" },
    set: false
  }
]);
```
_Result_
```json
{
  "customers": {
    "customerID-1": {
      "uid": "AYhGlquQYfOspZKxMb8w3TNTDYT2",
      "firstName": "John",
      "lastName": "Doe"
    }
  }
}
```

#### Example 2
This will replace "firstName" and "lastName" of "customerID-1" with "age" and "genre".
```javascript
flatte.do([
  {
    ref: "customers/customerID-1",
    data: { "age": 12, "genre": "Male" },
    set: true
  }
]);
```
_Result_
```json
{
  "customers": {
    "customerID-1": {
      "uid": "AYhGlquQYfOspZKxMb8w3TNTDYT2",
      "age": 12,
      "genre": "Male"
    }
  }
}
```

> _We recommend you to think various complex scenarios and make some tests. [Flatte Manifest Builder](https://flatte.maxabab.com/) will help you to create a manifest and you can run your tests, easily_