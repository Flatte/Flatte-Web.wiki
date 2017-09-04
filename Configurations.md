You can set/change flatte settings where ever you want as below. After configure you can use "db" or "do" functions.
```javascript
flatte.settings({
  debug: false,
  baseRef: "/",
  con: firebase,
  manifest: {},
  predefined: {}
});
```

### Debug
This option allows you to see progress of "flatte.do" in console. Action will return results. All actions will be stored inside flatte. You can get these action informations by writing "flatte.do.getDebug()" command.

**Available Options:** true / false.