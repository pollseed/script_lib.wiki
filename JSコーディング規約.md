# 命名規則

## コンストラクタ
```.js
var myAction = new MyConstructor();

function MyConstructor() {
  console.log("constructor");
}
```

## メソッド
```.js
function getName() {
  var name = "pollseed";
  return name;
}
```

## 変数名
```.js
# ローカル変数
var new_password = "Jafe2351FO+EHas;ftj3423eOfdGLEJSFI";
var old_break_password = "yukkurisiteittene";

# グローバル変数、定数
var DAY = 24;
var WEEK = 7;
var MY_PROJECT_COMPANY = "幽閉サテライッツ2";
```

### ブール値
```.js
var bool_user_list, do_action, has_passwd, is_correct_user;
function boolUserList() {}
function doAction() {}
function hasPasswd() {}
function isCorrectUser() {}
```

## private関数
```.js
_protected()
__private()
```