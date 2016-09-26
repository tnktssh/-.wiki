# ポートフォリオサイトを作ろう！

今まで作成してきたポートフォリオをそのまま使うのも良いですが  
作品が集まったらそれらをまとめるポートフォリオサイトを作ってみましょう  

## メリット

1. ポートフォリオサイト自体が作品になる
2. 簡単な自己紹介も混ぜれば印象に残る
3. 趣味のページのようなものなので自由にやりたいことをできる

ポートフォリオサイトといっても自分のホームページなので  
色々なアプローチがあると思います。  
レスポンシブにしてみたり、ギャラリーに凝ってみたり...  
とりあえず表現できてればOK！  
コードの綺麗さは今は気にせず、作りたいものを作ってみましょう！  

## さっそく作ろう！

それでは最初に簡単なhtmlファイルと  
reset.cssを用意しましょう。  
下記サンプルを参考に（そのままコピペでもOK！）ファイルを作ってみましょう！

__HTML__

```
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>ポートフォリオだよ！</title>
</head>
<body>
    <article>
        <header>
            <h1>
                ポートフォリオだよ！
            </h1>
            <nav>
                <ul>
                    <li>TOP</li>
                    <li>ABOUT</li>
                    <li>PORTFOLIO</li>
                </ul>
            </nav>
        </header>
        <section class="top">

        </section>
        <section class="about">

        </section>
        <section class="portfolio">

        </section>
    </article>
</body>
</html>
```

__reset.css__

reset.cssとは各ブラウザで標準で設定されているmarginやfont-sizeなどを  
一度リセットし、各ブラウザで同じスタイルが活かされるように用意されるcssファイルです。  
これは個人で作るのも良いですが、あらかじめ他の著名なフロントエンジニアの方々が  
作ったreset.cssがあるのでそちらを使いましょう。  

[http://tonost.com/](http://tonost.com/2015/03/10/%E3%80%90css%E3%80%91%E6%B1%BA%E5%AE%9A%E7%89%88%EF%BC%81%E3%83%AA%E3%82%BB%E3%83%83%E3%83%88css%E7%B7%8F%E3%81%BE%E3%81%A8%E3%82%81/)

上記リンクからどれかcssをコピーし、  
reset.cssというcssファイルに張り保存しましょう。  

## TIPS

デフォルトのフォントをちょっと変えてみたい、  
英字にアクセントをつけてみたい。。。  
なんて考えがあったらGoogle fontsを使ってみましょう！  
多用するとページが重くなりますが、無料で種類も豊富に揃っているので  
これだ！というフォントがあったら使ってみましょう！

[Google Fonts](https://fonts.google.com/)

__Google fontsの説明は下記を参照に__

[OXY NOTES](http://oxynotes.com/?p=8121)

また、下記サイトは基本的なことを網羅しているので
少しボリュームがありますが未読の方は読んでみたほうがいいと思います

[Webデザインレシピ](http://webdesignrecipes.com/web-developers-guide-to-getting-a-start-up-and-running/)