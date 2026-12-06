# はろー JavaScript

## ~ avatar

JavaScriptをつかって @boardname@ をこーどするほうほうをまなびたいですか？このすてっぷばいすてっぷのぷろじぇくとにしたがってはじめよう。

## ~

## すてっぷ 1 - てんめつはーと

ぶろっくをとりだして、**てんめつするはーと** のあにめーしょんをつくることからはじめましょう。
それは、2つの ``||basic:show leds||`` ぶろっくを ``||basic:forever||`` るーぷのなかにかさねることでできます。

```blocks
basic.forever(function () {
    basic.showLeds(`
        . # . # .
        # # # # #
        # # # # #
        . # # # .
        . . # . .
        `)
    basic.showLeds(`
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        `)
})
```

## すてっぷ 2 - ぶろっくを JavaScriptに へんかん

えでぃたのじょうぶにある **{} JavaScript** ぼたんをくりっくして、**ぶろっくをJavaScriptにへんかんしよう**。

![JavaScriptへの きりかえ](/static/mb/blocks2js/toggle.gif)

JavaScriptえでぃたがよみこまれると、こーどはつぎのようになります:

```typescript
basic.forever(function () {
    basic.showLeds(`
        . # . # .
        # # # # #
        # # # # #
        . # # # .
        . . # . .
        `)
    basic.showLeds(`
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        `)
})
```

みためはかなりちがいますが、JavaScriptこーど（てきすと）もぶろっくとおなじいみです。こーどにこめんとをくわえて、なにをするのかせつめいしましょう。こめんとは ``//`` ではじまるぎょうです。

```typescript
// this is the "forever" block.
// It makes the code inside of it run in a loop, over and over again.
basic.forever(function () {
    // this is the "show leds" block. 
    // It reads the text (. # . ...) to figure out which LED is on.
    // '.' means off and '#' means on
    basic.showLeds(`
        . # . # .
        # # # # #
        # # # # #
        . # # # .
        . . # . .
        `)
    // this is the second "show leds" block. 
    // all LEDs are off so it only contains '.' characters.
    basic.showLeds(`
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        `)
// Every open bracket '{' or parenthesis '(' needs to be closed with a matching '}' or a ')'
})
```

こめんとはぶろっくにもひょうじされます。どのようにみえるかみたいばあいは、**ぶろっく** にすばやくきりかえてもどそう。

## すてっぷ 3 - LEDを すこし かえよう

2つめの ``basic.show leds`` もじれつのなかに、ちいさなはーとをえがきましょう。そのために、``.`` のもじのいくつかを ``#`` におきかえます。へんこうをおこなうと、しみゅれーたがさいきどうして、ぶろっくでこーでぃんぐしているときとおなじようにあにめーしょんがかわるはずです。

```typescript
basic.forever(function () {
    basic.showLeds(`
        . # . # .
        # # # # #
        # # # # #
        . # # # .
        . . # . .
        `)
    // turning on a few LEDs
    basic.showLeds(`
        . . . . .
        . # # # .
        . # . # .
        . . # . .
        . . . . .
        `)
})
```

## すてっぷ 4 - 「こーどを こわしちゃった！」

JavaScriptは、こーどの _こうぶん_（こうぶんとは、ことばやきごうのただしいつかいかたです）にとてもうるさいことがあります。もじが1つまちがったばしょにあるだけで、ふたたびうごくことをきょひします。**たくさんまちがえるのは、とてもふつうのことです！** まほうのとりっくでほとんどのじょうきょうにたいしょするほうほうをみましょう: **もとにもどす** です。

えでぃたにらんだむなてきすとをついかして、こーどをこわしてみましょう。すうびょうご、めっせーじをかくときにたいぷみすをしたときのように、こーどのしたになみせんがひょうじされるはずです。

![なみせんのある JavaScript](/static/mb/blocks2js/squiggles.png)

こーどえでぃたは、こーどをじっこうするまえに、このえらーをほんとうにしゅうせいするひつようがあります。なみせんのうえにまうすをおくと、なにがまちがっているかのせつめいがえられます...それはもっとこんらんするようにきこえるかもしれません！ 

![なみせんと めっせーじのある JavaScript](/static/mb/blocks2js/squigglesmessage.png)

これはだいじょうぶです。こーどにえらーがなくなるまで、**もとにもどす** をつかってへんこうをさかのぼろう。

* こーどがただしくなるまで、**もとにもどす** ぼたん（したのつーるばー）をくりっくしよう。 
* もどしすぎたら、**もとにもどしたののやりなおし** をくりっくすると、まえのこーどがもどります。

## すてっぷ 5 - つーるぼっくすから こーどを どらっぐ

![こーどすにぺっとを どらっぐする れい](/static/mb/blocks2js/dragblock.gif)

あたらしいこーどをかくことは、それをへんこうすることよりもすこしむずかしいです。こうぶんをまだしらないためです。
でもよいにゅーすがあります。つーるぼっくすからこーどのすにぺっとをどらっぐできます...ぶろっくとおなじように。**きほん** かてごりをくりっくして、``||basic:show leds||`` こーどぶろっくをJavaScriptえでぃたにどらっぐして、あたらしいがぞうをついかしよう。

```typescript
basic.forever(function () {
    basic.showLeds(`
        . # . # .
        # # # # #
        # # # # #
        . # # # .
        . . # . .
        `)
    basic.showLeds(`
        . . . . .
        . # # # .
        . # . # .
        . . # . .
        . . . . .
        `)
    // this is the new code snippet dragged over from the toolbox
    basic.showLeds(`
. . . . .
. . . . .
. . # . .
. . . . .
. . . . .
`)
})
```

## ~ avatar

よくできました！てきすとぷろぐらみんぐげんごをつかってこーでぃんぐしたところです！ぶろっくからはじめて、それらをJavaScriptにへんかんし、てきすととしてぶろっくのなかのこーどをへんこうするほうほうをまなびました。わあ、もうぷろですね！[ぶろっくからJavaScriptへ](/courses/blocks-to-javascript) にもどって、べつのちゃれんじをつづけよう。

## ~
