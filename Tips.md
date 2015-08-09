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
※具体的にはIE8以前、Firefox4以前、Safari4以前、Chrome4以前  →  セキュリティ的にも問題あるので、ユーザに勧告するべき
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

console.log(myHuman); // {"name": "pollseed", "age": 34, "type": "animal", "planet": "earth"}
console.log(myHuman.__proto__); // {"type": "animal", "planet": "earth"}
console.log(myHuman.__proto__.__proto__); // {}
console.log(myHuman.__proto__.__proto__.__proto__); // null
console.log(myHuman.__proto__.__proto__.__proto__.__proto__); // エラー

// プロトタイプチェーン
{"name": "pollseed", "age": 34, __proto__: {"type": "animal", "planet": "earth", __proto__: {toString: function() {}}}}
// prototypeの以上挙動から、prototypeと同名の変数を書き換えるということは、オブジェクト自身に新しく作ることにほかならない
myHuman.type = "human";
{"name": "pollseed", "age": 34, "type": "human", __proto__: {"type": "animal", "planet": "earth", __proto__: {toString: function() {}}}}

// 対応していない残念なブラウザ対応
var newHuman = function(name, age) {
  if (!name || !age) {
    return {};
  }
  function human() {};
  human.prototype.name = name;
  human.prototype.age = age;
  return new human;
}
Object.create = Object.create || newHuman;
```