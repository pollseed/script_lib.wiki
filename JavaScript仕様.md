# ガベージコレクタ
* メモリの解放を行う必要はなく、不要になった変数をコンピュータのメモリ部分から該当コードを除去することでオートメモリリリースが可能になっている
* クロージャとは、このガベージコレクタによって削除される変数を守ることにほかならない
* 要は、クロージャはメモリの変数除去を守るわけなので、メモリリークの原因になりやすい
* なお、削除される変数は実行時にJavaScriptエンジンによる操作のため、JavaScriptコードで直接触れることはできない
```.js
// 初期化前）タイミングとして、hogeが初期化処理をされ終わりコードの実行のタイミングでは、`var fuga = 'fuga';`は存在しなくなる。
var hoge = (function() {
  var fuga = 'fuga';
  return { fuga: fuga };
})();
console.log(hoge.fuga);
// 初期化後）イメージとしては、このように変数自体がなく、hoge.fugaと呼ばれる時に値を返すという処理しか行っていない
var hoge = (function() {
  return { fuga: "fuga" };
})();
```

## Ajaxにおけるクロージャメモ
```.js
var hoge = {
  fuga: 'fuga',
  piyo: function() {
    // thisの実行ポインタがajax処理に移る前に退避させておく
    var that = this;
    $.ajax( {
      success: function() {
        console.log(that.fuga);
      }
    });
  }
};
hoge.piyo();
```