# 新規インスタンスに対しオブジェクトIDを変更
```.js
var RememberObjectId = (function() {
  var objectId = 0;
  return function() {
    objectId += 1;
  };
  return {
    getObjectId: function() {
      return objectId;
    }
  };
}());

var RememberObjectId = (function() {
  var objectId = 0;
  NewRememberObjectId = function() {
    objectId += 1;
  };
  NewRememberObjectId.prototype.getObjectId = function() {
    return objectId;
  };
  return NewRememberObjectId;
}());
```