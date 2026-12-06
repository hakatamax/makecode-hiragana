# プロジェクト: 無線プロジェクト

このぷろじぇくとでは、2つの micro:bit をこーでぃんぐし、むせんぶろっくをつかってそのかんででーたをそうじゅしんします。いちぶのぷろじぇくとでは、2つのべつべつのぷろぐらむがあるばあいもあります: 1つはでーたをうけとり、もう1つはでーたをそうしんします。

## プロジェクトのアイデア

### 止まれ、泥棒!
だれかがどあをひらけたときにがめんあにめーしょんでしらせる、しんしつようのけいほうしすてむをせっけいしよう。1つの micro:bit をどあにとりつけ、かそくどせんさーをつかって、うごかされているときにむせんでしんごうをそうしんできます。

### インタラクティブアート
べつの micro:bit からむせんでにゅうりょくとしてなにかをうけとり、それにもとづいてなにかをひょうじするいんたらくてぃぶなげいじゅつさくひんをさくせいしよう。 

### 3音キーボード
これは、もくせいのかいがかきまぜぼうとどうてーぷをつかって micro:bit の3つのぴんのそれぞれにせつぞくする、かんたんな3おときーぼーどです。

![どうてーぷつき きーぼーど](/static/courses/csintro/radio/keyboard-copper-tape.png)
_Keyboard with copper tape connections_
 
きーがおされると、むせんでかずを2ばんめの micro:bit にそうしんし、てきせつなおとをならします。これにより、さいしょの micro:bit の3つのぴんのそれぞれをつかってことなるおとをならせます。

![おんぷを ならす 2つめの micro:bit](/static/courses/csintro/radio/microbit-number-two.png)
_Second micro:bit that plays the notes_

### ~ hint

#### ボーナス

このぷろじぇくとはたっちぴんにゅうりょくをつかいます。micro:bit がぴんやぴんにせつぞくされたものへのおうかをどのようにけんしゅつするかを、このびでおでみよう:

https://www.youtube.com/watch?v=GEpZrvbsO7o

### ~

#### 3音キーボードプログラム

```blocks
let sound = 0
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        sound = 349
        music.playTone(sound, music.beat(BeatFraction.Half))
    } else if (receivedNumber == 1) {
        sound = 392
        music.playTone(sound, music.beat(BeatFraction.Half))
    } else if (receivedNumber == 2) {
        sound = 440
        music.playTone(sound, music.beat(BeatFraction.Half))
    }
})
input.onPinPressed(TouchPin.P0, () => {
    sound = 0
    radio.sendNumber(sound)
    basic.showLeds(`
        . . # . .
        . # . # .
        . # . # .
        . # . # .
        . . # . .
        `)
    basic.pause(500)
    basic.clearScreen()
})
input.onPinPressed(TouchPin.P1, () => {
    sound = 1
    radio.sendNumber(sound)
    basic.showLeds(`
        . . # . .
        . # # . .
        . . # . .
        . . # . .
        . # # # .
        `)
    basic.pause(500)
    basic.clearScreen()
})
input.onPinPressed(TouchPin.P2, () => {
    sound = 2
    radio.sendNumber(sound)
    basic.showLeds(`
        . # # # .
        # . . # .
        . . # . .
        . # . . .
        # # # # .
        `)
    basic.pause(500)
    basic.clearScreen()
})
basic.showLeds(`
    # # # # #
    # # # # #
    . . . . .
    . . . . .
    . . . . .
    `)
basic.clearScreen()
```

かいけつりんく: [makecode.microbit.org/_iXKbWu8f2H60]()

### 無線テニス
このぷろじぇくとでは、てにすらけっとが micro:bit の LED がめんにぼーるをこうごにひょうじします。らけっとをふると、ぼーるが1つの micro:bit のがめんからきえ、もう1つの micro:bit のがめんにあらわれます。

![むせん てにすの らけっと](/static/courses/csintro/radio/radio-tennis-racquets.jpg)
_Radio Tennis racquets (made from cardboard)_

## 振り返り

やく150〜300ごのみじかいふりかえりをかき、つぎのてんにこたえよう:

* どのようなぷろじぇくとをおこないましたか? なにをえらぶかをどのようにきめましたか?
* ぷろじぇくとはむせんつうしんをどのようにつかっていますか?
* そうしんがわとじゅしんがわの micro:bit ようのべつべつのぷろぐらむがありますか? それともりょうほうに1つのぷろぐらむですか?
* ぷろじぇくとでほこりにおもうことをせつめいしよう。
* このぷろぐらむのせっけいかていでこんなんだったてんをせつめいし、どのようにかいけつしたかをせつめいしよう。
* てすたーはどんなふぃーどばっくをあたえてくれましたか? それはせっけいのかいぜんにどのようにやくたちましたか?
* もっとじかんがあったら、ぷろじぇくとをどのようにかいぜんしますか?
* MakeCode ぷろぐらむをこうかいし、りんくをふくめよう。