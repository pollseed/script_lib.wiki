# 新規インスタンスに対しオブジェクトIDを変更
```.js
// モジュール的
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

// 特権的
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

# createパターン
対応していないブラウザがあるが、そんなブラウザ使うのはやめたほうがいいと思う
```.js
var human = {
  type: "animal",
  planet: "earth"
};

var newHuman = function(name, age) {
  var _newHuman = Object.create(human);
  _newHuman.name = name;
  _newHuman.age = age;
  return _newHuman;
}
var myHuman = newHuman('pollseed', 34);
var friend = newHuman('Tom', 35);
```