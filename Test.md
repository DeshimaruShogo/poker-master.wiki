# Welcome to the poker-master wiki!

今回は関数に関連するローカル変数というものを勉強しておきましょう。
例えば関数の中で「myname="php";」を定義して、「return"hi!myname="php";」を定義して、「return"hi!name from myname";」と書いたとしましょう。「phpさんから誰々さんへこんにちは」を返す関数を作りたくて、内側にmyname";」と書いたとしましょう。「phpさんから誰々さんへこんにちは」を返す関数を作りたくて、内側にmyname という変数を定義してみました。

```php
// index.php
<?php

function sayHi($name = "blue") {
    $myname = "php"; // ローカル変数
    return "hi! $name from $myname";
}

echo sayHi();
echo $myname;
```

これを実行させるとどうなるかというと、「hi! taguchi from php」と表示されてるのが分かるかと思います。
さり気なく導入しましたが、$myname がローカル変数になります。
どういう意味かというと、「この関数のコードブロック内で定義された変数は、その中でしか有効じゃないよ」ということを理解しておくようにしてください。
例えば $myname を関数の外で表示させたい、とした場合、「さっき設定したから php と表示されるはずだろう」と思うかもしれませんが、そんなものないよ、と怒られたのが分かるかと思います。
index.php
<?php

$myname = "php";

function sayHi($name = "blue") {
    return "hi! $name from $myname";
}

echo sayHi();
echo $myname;
このように、関数の中で設定した変数はその中だけで有効、ということを肝に銘じておくようにしてください。
更にややこしい場合は、例えば関数の外で「myname="ruby"」が定義されていて、関数でもmyname="ruby"」が定義されていて、関数でもmyname を使う場合、関数内でその値を変更しているように見えますが、ここで表示されるのは "ruby" になっているのが分かるかと思います。
index.php
<?php

$myname = "ruby";

function sayHi($name = "blue") {
    $myname = "php"; // ローカル変数
    return "hi! $name from $myname";
}

echo sayHi();
echo $myname;
最後の変数は、最初の変数と一緒で、関数内の $myname は全く関係ない、ということになりますので、関数内で使ってる変数はそこの中だけで有効というのを覚えておくようにしてください。
ちょっとした違いなのですが、これが分かっているか、いないかで、間違いが見つけられなかったりしますので、気をつけておくようにしてください。
`