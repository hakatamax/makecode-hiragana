# プロジェクト: 楽器

これは、おんぷのしーけんすをほぞんするためにはいれつをつかうがっきをさくせいすることにちょうせんするぷろじぇくとです。おんぷのはいれつは、ぼたんの1つがおされるなどのにゅうりょくがはっせいしたときや、ぴんの1ついじょうがゆうこうかされたときにさいせいできます。
 
りそうてきには、micro:bit は、ぎたーのかたちやおるごーるなど、なんらかのきょうたいにとりつけるべきです。さまざまなしゅるいのがっきをみることからはじめて、micro:bit のまわりにこうちくしたいかたちのかんかくをえよう。

![micro:bit ぎたー](/static/courses/csintro/arrays/microbit-guitar.png)

こうさくみせでかえるだんぼーるといろつきのぱたーんいりがむてーぷでつくられたぎたーのれいはこちらです。 

## ギターコードの例

これは、ぎたーをほじしてかたむけながら、micro:bit のかそくどせんさーをつかってことなるおとをならすぷろじぇくとのれいです。A ぼたんをおすと、げんざいのおとがはいれつにほぞんされます。10おとののち、くりかえされるめろでぃがえんそうされます。B ぼたんをおすとはいれつがくりあされ、さいしょからやりなおします。

### ソングメイカー

```blocks
let currentNote = 0
let list: number[] = []
basic.forever(() => {
    if (list.length < 10) {
        currentNote = input.acceleration(Dimension.X) + 1300
        music.ringTone(currentNote)
    } else {
        basic.showLeds(`
            . . # . .
            . # . # .
            # . . . #
            . # . # .
            . . # . .
            `)
        for (let value of list) {
            music.playTone(value, music.beat(BeatFraction.Whole))
        }
    }
})
input.onButtonPressed(Button.A, () => {
    if (list.length < 10) {
        list.push(currentNote)
        basic.showNumber(10 - list.length)
    }
})
input.onButtonPressed(Button.B, () => {
    list = []
    basic.clearScreen()
})
```

## 音符と配列を使う

おんがくぶろっくをはいれつにせつぞくすることで、おんぷのはいれつをさくせいできます。おんぷはことばであらわされます (れい: しんんなかのど、たかいど) が、じっさいはかずです。それらのかずにたいしてすうがくえんざんをおこない、うたのおんていをへんこうできます。
 
はいれつでおんぷをさくせいするほうほうのれいはこちらです。ぼたん A ははいれつのすべてのおとをならします。ぼたん B はおとを2ばいのしゅうはすうでならします (が、もとのおとはへんこうしません)。

```blocks
let list: number[] = []
let value = 0
input.onButtonPressed(Button.A, () => {
    for (let value of list) {
        music.playTone(value, music.beat(BeatFraction.Whole))
    }
    basic.pause(1000)
})
input.onButtonPressed(Button.B, () => {
    for (let value of list) {
        music.playTone(value * 2, music.beat(BeatFraction.Whole))
    }
    basic.pause(1000)
})
list = [262, 392, 330, 392, 262]
```

『りすとのようそのあたいのための for』るーぷはあたいのいちじてきなこぴーをつくるので、あたいをへんこうしても、はいれつのもとのようそはへんこうされないことをおぼえよう。はいれつのあたいをえいきゅうにへんこうしたいばあい (おんがくをますますたかいきーにてんちょうするなど) は、つぎのような for るーぷがつかえます:

```blocks
let list: number[] = []
input.onButtonPressed(Button.AB, () => {
    for (let index = 0; index <= list.length - 1; index++) {
        list[index] = list[index] * 2
    }
})
```

## 振り返り
やく150〜300ごのみじかいふりかえりをかき、つぎのてんにこたえよう:

* がっきをどのようにきめたかせつめいしよう。どのようなぶれいんすとーみんぐのあいであをかんがえだしましたか? 
* ほんもののがっきとどのようなとくせいをきょうゆうしていますか? なにがゆにーくですか?
* つかったはいれつのたいぷ (かず、もじれつ、おんぷ) と、それがぷろじぇくとでどのようにきのうするかをせつめいしよう。
* このぷろぐらむをさくせいするかていでおどろいたことはなんでしたか?
* このぷろぐらむのせっけいかていでこんなんだったてんをせつめいし、どのようにかいけつしたかをせつめいしよう。
* てすたーはどんなふぃーどばっくをあたえてくれましたか? それはがっきのかいぜんにどのようにやくたちましたか?
* MakeCode ぷろぐらむをこうかいし、りんくをふくめよう。