# はじめのぶろっく

## ~ hint

ぶろっくのちしきをつかって、JavaScriptをよりはやくまなぼう。

## ~

MakeCodeは、ぶろっくをJavaScriptに、そしてもどすことができます。ぶろっくでぷろぐらむをはじめてから、JavaScriptにじゃんぷするのは、こーどのさぎょうをはじめるかんたんなほうほうです。

## ぶろっくで やってから へんかんしよう

ぶろっくえでぃたにはかなりなれていて、JavaScriptにはまだなれているとちゅうですか？MakeCodeは、どんなぶろっくこーどでもJavaScriptにへんかんできます。じっさいにみてみましょう。

* こーどえでぃたで、かんたんなぷろぐらむをつくろう。

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showLeds(`
        . . . . .
        . . . . .
        . . # . .
        . . . . .
        . . . . .
        `)
})
```

* うえのめにゅーの **{} JavaScript** ぼたんをくりっくすると、ぶろっくをJavaScriptにへんかんできます。じゃーん！

```typescript
input.onButtonPressed(Button.A, function () {
    basic.showLeds(`
        . . . . .
        . . . . .
        . . # . .
        . . . . .
        . . . . .
        `)
})
```

## ぶろっくに もどろう

またぶろっくでへんしゅうすることにもどりたいですか？MakeCodeは、あなたのJavaScriptこーどをぶろっくにへんかんしなおせます。

* いくつかのてん `.` をはっしゅまーく `#` におきかえよう。

```typescript
input.onButtonPressed(Button.A, function () {
    basic.showLeds(`
        . . . . .
        . . # . .
        . # # # .
        . . # . .
        . . . . .
        `)
})
```

### ~ hint

JavaScriptこーどをへんこうしたら、なにもうごかなくなりました。あかいなみせんがたくさんみえて、りゆうがわかりません...ぱにっくにならないで、**もとにもどす** ぼたんをつかって、すべてがふたたびうごくようになるまでへんこうをもとにもどそう。

### ~

* うえの **ぶろっく** ぼたんをくりっくすると、JavaScriptをぶろっくにもどせます。

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showLeds(`
        . . . . .
        . . # . .
        . # # # .
        . . # . .
        . . . . .
        `)
})
```

## はいいろの ぶろっくは よい しるし！

もっとふくざつなJavaScriptをかきはじめたら（かいているのはすばらしいことです！）、MakeCodeがそれをぶろっくにもどせないばあいがあります。そのばあい、ぶろっくこーどのなかに _はいいろのぶろっく_ がひょうじされます。それらは、ぶろっくにはふくざつすぎるJavaScriptのかいをあらわしています。

* **JavaScript** にもどって、2つめのふれーむをたして、あにめーしょんをつくろう。これはJavaScriptではできるけれど、ぶろっくではできないことです。

```typescript
input.onButtonPressed(Button.A, function () {
    basic.showLeds(`
        . . . . .    . . . . .
        . . # . .    . # # # .
        . # # # .    . # # # .
        . . # . .    . # # # .
        . . . . .    . . . . .
        `)
})
```

* **ぶろっく** えでぃたにいくと、ぼたんのはんどらーのなかにおおきな **はいいろ** のぶろっくがみえます。これは、ぶろっくにはふくざつすぎるこーどをつくっているためです。ほめことばだとおもいおう！

```blocks-ignore
input.onButtonPressed(Button.A, function () {
    basic.showLeds(`
        . . . . .    . . . . .
        . . # . .    . # # # .
        . # # # .    . # # # .
        . . # . .    . # # # .
        . . . . .    . . . . .
        `)
})
```
