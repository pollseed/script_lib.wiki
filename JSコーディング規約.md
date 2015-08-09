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
function boolUserList() {} // 汎用的なものに
function doAction() {} // 動作に対して
function hasPasswd() {} //含有
function isCorrectUser() {} //状態
```

### 文字列
```.js
var user_str, user_id, user_date, user_html, user_msg, user_name, user_text, user_type;
function userStr() {}
function userId() {}
function userDate() {}
function userHtml() {}
function userMsg() {}
function userName() {}
function userText() {}
function userType() {}
```

### 整数
```.js
var page_int, i, j, k, page_count, page_index, page_time;
function pageInt() {}
function pageCount() {}
function pageIndex() {}
function pageTime() {}
```

### 数値
```.js
var page_num, x, y, z, x_coord, page_ratio;
function pageNum() {}
function xCoord() {}
function pageRatio() {}
```

### 関数
```.js
var fn_sync, curry_user, destroy_user, remove_user, empty_user_list, fetch_user_list, get_user_list, make_user, on_mouserover, save_user_list, set_user_id, store_user_list, update_user_list;
function fnSync() {}
function curryUser() {}
function destroyUser() {}
function removeUser() {}
function emptyUserList() {}
```

## private関数
```.js
_protected()
__private()
```