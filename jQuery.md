# 記法
`$`プロトタイプ関数かjQUeryどちらか
```.js
// プロトタイプ
(function($) {
  console.log($);
});

// jQuery
(function($) {
  console.log($);
})(jQuery);
```