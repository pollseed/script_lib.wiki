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