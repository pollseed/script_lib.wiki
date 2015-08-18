# DOMアクセスについて
* DOMアクセスは可能な限り避ける。特に、ループ処理でDOMアクセスを入れない
* DOM参照をローカル変数に退避させて、共通処理を行い、余計なDOMアクセスを防ぐ
* アクセス過多な要素には`id`を付与して、`document.getElementById('id')`で呼び出すこと。高速だからね。

# イベントについて
* W3C対応
* ブラウザ対応
```.js
var button = document.getElementById('button');
if (document.addEventListener) {
  // W3C
  button.addEventListener('click', handler__, false);
} else if (document.attachEvent) {
  // IE
  button.attachEvent('onclick', handler__);
} else {
  button.onclick = handler__;
}
```

## バブリング
このサイトが超絶わかりやすい  
http://blog.neo.jp/dnblog/index.php?module=Blog&action=Entry&blog=pg&entry=3107&rand=ef81c

```.js
var e = window.event;
// 伝搬させない
if (typeof e.stopPropagation === "function") {
  e.stopPropagation();
}
if (typeof e.cancelBubble !== "undefined") {
  e.cancelBubble = true;
}

// バブリングはさせるが、動作は消す
if (typeof e.preventDefault === "function") {
  e.preventDefault();
}

// jsの処理は行うけど、html上の動きを停止させておく
if (typeof e.returnValue !== "undefined") {
  e.returnValue = false;
}
```

# XMLHttpRequest
リモートスクリプティング
```.js
var xhr, i, activeXids = [ 'MSXML2.XMLHTTP.3.0', 'MSXML2.XMLHTTP', 'Microsoft.XMLHTTP' ];
if (typeof XMLHttpRequest === "function") {
  xhr = XMLHttpRequest();
} else {
  // IE6以下対応(ActiveX識別子のリストを回す)
  for (i = 0; i < activeXids.length; i += 1) {
    try {
      xhr = new ActiveXObject(activeXids[i]);
      break;
    } catch(e) {}
  }
}

xhr.onreadystatechange = function() {
  if (xhr.readyState !== 4) {
    // 完了してた
    return false;
  }
  if (xhr.status !== 200) {
    // 正常ステータス
    return false;
  }
  document.body.innerHTML += "<pre>" + xhr.responseText + "<\/pre>";
};

xhr.open("GET", "hoge.html", true);
xhr.send("");  
```

# 配備(作法)
## 束ねる
* `cat jquery.js hoge.js fuga.js piyo.js >all.js`

## .htaccessファイルを追加
### 圧縮 
```.htaccess
AddOutputFilterbyType DEFLATE text/html text/css text/plain text/xml
application/javascript application/json
```
### ヘッダ
```.htaccess
ExpiresActive On
ExpiresByType application/x-javascript "access plus 10 years"
```

## CDN
* jsファイルをgoogle, microsoft, yahooのCDNのホスティングを利用しておく

## ファイル
* jsスクリプトタグを`</body>`直前に置いておくと、他のファイルのダウンロードが完了後に読み込まれる

```.html
<!-- ng -->
<html><head><title>hoge</title>
<script src="hoge1.js"></script><script src="hoge2.js"></script><script src="hoge3.js"></script><script src="hoge4.js"></script></head>
<body>hoge</body></html>

<!-- ok -->
<html><head><title>hoge</title></head>
<body>hoge<script src="hoge1.js"></script><script src="hoge2.js"></script><script src="hoge3.js"></script><script src="hoge4.js"></script></body></html>
```