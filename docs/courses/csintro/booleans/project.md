# プロジェクト: ブール値

![2にんよう げーむの ぼーどの れい](/static/courses/csintro/booleans/two-player.jpg)

このぷろじぇくとでは、ぶーるへんすう、ぶーるえんざんし、そしておそらくらんだむかんすうをつかう micro:bit ぷろぐらむをかんがえだします。
 
## プロジェクトに期待すること

でざいんしんきんぐのあぷろーちにしたがい、ぷろじぇくとがこれらのしようをみたすことをかくにんしよう:

* 2つよりおおくのぶーるへんすうがいみのあるほうほうでじっそうされている。
* micro:bit ぷろぐらむは、ぷろぐらむにふかけつなほうほうでぶーるあたいをつかう。
* ぷろぐらむはいとしたとうりにこんぱいるされじっこうされ、こーどにいみのあるこめんとをふくむ。
* かかれたふりかえりにっきのえんとりをていきょうする。

## 入力

micro:bit をつうじてりようできるさまざまなにゅうりょくをすべてこうりょすることをわすれないでください。

### 使える入力

* かそくど
* ひかりれべる
* かいてん
* ぼたんがおされた
* こんぱすのほうい
* おんど
* じっこうじかん
* ふられたとき
* ぼたんがおされたとき
* ろごがしたのとき
* ろごがうえのとき
* ぴんがおされたとき
* がめんがしたのとき
* がめんがうえのとき
* ぴんがおされた

## プロジェクトのアイデア

ぶーるへんすうやらんだむなあたいをつかってつぎをさくせいしよう:

* ぼーどげーむ、げーむのこま、micro:bit ようのほるだー (またはゆにっと3: へんすうのぼーどげーむをかいりょうする)
* げんざい/きぞんのぼーどげーむへのなんらかのかいぞう
* まじっくえいとぼーるの micro:bit ばーじょん

## プロジェクトの例

### 日焼け止めモニター

micro:bit はひやけとめのぼとるにとりつけられ、おんどとひやけとめがひつようかどうかについてのじょうほうをていきょうします:

* micro:bit をふると、げんざいのおんどをかしでほうこくします。
* ぼたん A は、ひやけとめをつかうべきかどうかをつたえるあにめーしょんをひょうじします (はれやくもりのにち、しかしよるやおくないではない)。
* ぼたん B はひかりれべるをそくていし、70どよりたかく **かつ** とてもあかるいばあい、たいようのあいこんをひょうじします。70どよりたかくあかるさがひくいばあい、くもりのきごうをひょうじします。くらいばあい、よるのあいこんをひょうじします。じっさいのどうさはこちらでかくにんしよう: [youtu.be/VmD-dcZZQFc](here) (0:18)

#### 日焼け止めコード

```blocks
input.onButtonPressed(Button.B, () => {
    if (128 > input.lightLevel() && 0 < input.lightLevel() && input.temperature() > 22) {
        basic.showLeds(`
            . # . # .
            # . . . #
            . . . . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . # # # .
            # . . . #
            . . . . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . # # # .
            # . . . #
            . # . # .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . # # # .
            # . . . #
            . # # # .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . . . . .
            . # . # .
            . . . . .
            . # # # .
            # . . . #
            `)
    } else {
        basic.showLeds(`
            # . . . .
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . # . . .
            # # . . .
            . . . . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . . # . .
            . . # . .
            # # # . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . . # # .
            . . # . .
            # # # . .
            # . . # .
            . . . . .
            `)
basic.showLeds(`
            . . # # #
            . . # . .
            # # # . .
            # . . # .
            # . . . #
            `)
basic.showLeds(`
            . . . . .
            . # . # .
            . . . . .
            # . . . #
            . # # # .
            `)
    }
})
input.onButtonPressed(Button.A, () => {
    if (input.temperature() < 22 && input.temperature() > 6) {
        basic.showLeds(`
            . . . . .
            . . . . .
            . . # . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . . . . .
            . . # . .
            . # # # .
            . . # . .
            . . . . .
            `)
basic.showLeds(`
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            # # # # #
            # # # # #
            # # # # #
            # # # # #
            # # # # #
            `)
    } else {
        basic.showLeds(`
            . . . . .
            . . . . .
            . . # . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            `)
basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
    }
})
input.onGesture(Gesture.Shake, () => {
    basic.clearScreen()
    basic.showNumber(input.temperature() * 2 + 32)
})
```

かいけつりんく: [ひやけとめもにたー](https://makecode.microbit.org/_Atd9Wti3MiUj)

### 2人用ゲーム

これは、micro:bit がらんだむなほうこうをさすやじるしをひょうじするぼーどげーむのれいです。かみのはんれいは、ぷれいやーがとらなければならないさまざまなあくしょんをしめし、ぶーるへんすうをつかってだれのばんかをついせきします。

**ぼーどげーむ:** ぼーどげーむのいちぶとしてぶーるへんすうとらんだむなあたいをつかおう (またはへんすうれっすんのぼーどげーむをかいりょうしよう)。ぼーどとこまと micro:bit ようのほるだーをつくろう。げんざいのぼーどげーむをかいぞうしてみよう。

![2にんよう げーむ ぷろじぇくと](/static/courses/csintro/booleans/two-player-game.png)

#### ボードゲームの矢印コード

```blocks
let player1Turn = false
let spin = 0
let delay = 0
input.onGesture(Gesture.Shake, () => {
    if (player1Turn == true && randint(0, 4) < 3) {
        basic.clearScreen()
        delay = 0
        while (delay < 500) {
            basic.showLeds(`
                . . # . .
                . # # . .
                # # # # .
                . # # . .
                . . # . .
                `)
            delay += 50
            basic.pause(delay)
            basic.showLeds(`
                . . # . .
                . # # # .
                # # # # #
                . . # . .
                . . . . .
                `)
            delay += 50
            basic.pause(delay)
            basic.showLeds(`
                . . # . .
                . . # # .
                . # # # #
                . . # # .
                . . # . .
                `)
            delay += 50
            basic.pause(delay)
            basic.showLeds(`
                . . . . .
                . . # . .
                # # # # #
                . # # # .
                . . # . .
                `)
            basic.pause(delay)
            delay += 50
            player1Turn = false
        }
    } else if (player1Turn) {
        basic.showString("Crash!")
        player1Turn = false
    } else if (randint(0, 4) < 3) {
        basic.clearScreen()
        delay = 0
        while (delay < 500) {
            basic.showLeds(`
                . . # . .
                . # # . #
                # # # # #
                . # # . #
                . . # . .
                `)
            delay += 50
            basic.pause(delay)
            basic.showLeds(`
                . . # . .
                . # # # .
                # # # # #
                . . # . .
                . # # # .
                `)
            delay += 50
            basic.pause(delay)
            basic.showLeds(`
                . . # . .
                # . # # .
                # # # # #
                # . # # .
                . . # . .
                `)
            delay += 50
            basic.pause(delay)
            basic.showLeds(`
                . # # # .
                . . # . .
                # # # # #
                . # # # .
                . . # . .
                `)
            basic.pause(delay)
            delay += 50
            player1Turn = true
        }
    } else {
        basic.showString("Crash!")
        player1Turn = true
    }
})
basic.forever(() => {

})
delay = 0
spin = 0
player1Turn = true
```

これは、micro:bit がらんだむなほうこうをさすやじるしをひょうじするぼーどげーむのれいです。かみのはんれいは、ぷれいやーがとらなければならないさまざまなあくしょんをしめします。 

ぼーどげーむのこーどのいちぶはこちらです。ぶーるへんすうをつかってだれのばんかをけっていします。player1Turn が false のばあい、ぷれいやー2のばんです。らんだむなかずがせいせいされ、75% のかくりつでやじるしをひょうじします (あたい 0、1、2 のばあい)。

```blocks
let player1Turn = false;
input.onGesture(Gesture.Shake, () => {
    if (player1Turn == true && randint(0, 4) < 3) {

    }
})
```

かいけつりんく: [やじるしぼーどげーむ](https://makecode.microbit.org/_1mY4wq4KPYiq)

## 振り返り

やく150〜300ごのみじかいふりかえりをかき、つぎのてんにこたえよう:

* ぶーるへんすうを micro:bit ぷろぐらむにどのようにとりいれましたか?
* ぶーるえんざんしを micro:bit ぷろぐらむにどのようにとりいれましたか?
* ぷろじぇくとでほこりにおもうことをせつめいしよう。
* このぷろじぇくとにとりくむじかんがもっとあったら、ついかしたりへんこうしたりするかもしれないことをせつめいしよう。
* MakeCode ぷろぐらむをこうかいし、りんくをふくめよう。