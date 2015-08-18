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