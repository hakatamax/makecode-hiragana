# たいみんぐげーと

## ~avatar

この ぷろじぇくとは、かていようの ざいりょうを つかって、たいみんぐげーとの げんりを せつめい するよ。

## ~

## たいみんぐげーと

2つの げーとが @boardname@ に つながって いて、とおる くるまを けんち できるよ。

![](/static/mb/projects/timing-gates/sketchgates.jpg "げーとの すけっち")

くるまが げーと ``0`` を とおると、[``||input:on pin pressed||``](/reference/input/on-pin-pressed) ぶろっくを つうじて @boardname@ に いべんとが おくられます。
@boardname@ は その じかんを へんすう ``t0`` に きろく します。

![](/static/mb/projects/timing-gates/sketchgate1.jpg "1つめの げーとの すけっち")

くるまが げーと ``1`` を とおると、[``||input:on pin pressed||``](/reference/input/on-pin-pressed) ぶろっくを つうじて @boardname@ に いべんとが おくられます。
@boardname@ は その じかんを へんすう ``t1`` に きろく します。

![](/static/mb/projects/timing-gates/sketchgate2.jpg "1つめの げーとの すけっち")

のこりは、すこしの すうがくと ぶつりだよ。げーとを よこぎるのに かかった じかんは、``t1 - t0`` の さで けいさん されるよ。
げーとの あいだの きょりを その じかんで わると、くるまの はやさが わかるよ！

![](/static/mb/projects/timing-gates/sketchmath.jpg "けいさんの すけっち")


## ざいりょう

* だんぼーる
* あるみほいる
* りょうめんてーぷ（かーぺっとよう てーぷ）
* わにぐちくりっぷ 4つ
* @boardname@ ぼーどと USBけーぶる

![](/static/mb/projects/timing-gates/materials.jpg "ざいりょう")

## ぶろっく

```cards
basic.showLeds(`
        . . . . .
        . . . . .
        . . # . .
        . . . . .
        . . . . .
        `)
input.onPinPressed(TouchPin.P0, function () {})
let t = 0
input.runningTime()
t - 1
control.eventTimestamp()
basic.showNumber(0)
```

## げーとを つくる

せんさーは、だんぼーるに 2まいの ほいるの ほそい てーぷを、できるだけ ちかづけて はって つくるよ。

だんぼーるに りょうめんてーぷを 2ほん はろう。ほごふぃるむを はがそう。

![](/static/mb/projects/timing-gates/tape.jpg "りょうめんてーぷ")

りょうめんてーぷの うえに あるみほいるを おこう。ほいるが しっかり くっつくように、てーぷに しっかり おしつけよう。

![](/static/mb/projects/timing-gates/stickfoil.jpg "ほいる せんさー")

てーぷの ほそい ぶぶんに ふれて いない ほいるを はがそう。それは、てーぷの ほそい ぶぶんの あいだと まわりの ほいる すべて だよ。これで よぶんな ほいるが なくなり、ほいるの ほそい ぶぶんの あいだに すきまが できるよ。すきまは、2つの ほいるの ほそい ぶぶんが たがいに ふれない くらいに しよう。

![](/static/mb/projects/timing-gates/spreadfoil.jpg "てーぷで はった ほいる")

それぞれの ほいるの ほそい てーぷに、わにぐちの すとりっぷを 1つずつ つなごう。

![](/static/mb/projects/timing-gates/connectsensor.jpg "せんさーを つなぐ ところ")

@boardname@ の ``GND`` と ``P0`` の ぴんに わにぐちぷらぐを つなごう。

![](/static/mb/projects/timing-gates/connectcrocs.jpg "@boardname@を つなぐ ところ")

げーとの じゅんびが できた！ きみの かいろは、したの しゃしんの ように なって いる はずだよ:

![](/static/mb/projects/timing-gates/sensordone.jpg "1つの げーと")


## こーどで くるまを けんちする

@boardname@ には、``GND`` と ぴんの あいだの かいろが けんち されたときに はっせい する いべんと [``||input:on pin pressed||``](/reference/input/on-pin-pressed) が あるよ。 
かいろの どうたいは、わいやーや じぶんの からだでも いいよ！
くるまの そこに ほいるを つけるよ。くるまが げーとの うえを とおると、2まいの ほいるの ほそい ぶぶんが つながって、かいろが とじて、いべんとが はっせい するよ。 

[こーど えでぃたー](/) を ひらいて、あたらしい ぷろじぇくとを はじめて、つぎの ぶろっくを たそう。ここでは ぴん ``P0`` を つかって いることに ちゅうい しよう。 

```blocks
basic.showLeds(`
        . . . . .
        . . . . .
        . . # . .
        . . . . .
        . . . . .
        `)
input.onPinPressed(TouchPin.P0, function () {
    basic.showLeds(`
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        `)
})
```

ゆびで こーどを てすとすると、りょうほうの ほそい てーぷを おすと LEDの れつが つくのが みえるよ。

https://youtu.be/zi_-NAmdDpY

## くるまを かいぞうする

この れっすんでは、てきとうな おもちゃの くるまを えらんで、そこに ほいるを はったよ。 
くるまが げーとを とおると、げーとの りょうがわが つながって、げーとが はたらくよ。じめんで しっかり つながるように、ほいるを じゅうぶんに たそう。

![](/static/mb/projects/timing-gates/carfoil.jpg "くるまに ほいるを つける ところ")

くるまを（ゆっくり）げーとに とおすと、``on pin pressed`` いべんとが はっせい するのが わかるよ。

https://youtu.be/M3DIUvDPlIA

## ~hint

いつも うまく いくとは かぎらない！ なぜ？ ときどき、ほいるが りょうほうの ほそい てーぷに じゅうぶんな じかん ふれて いなくて、けんち できない ことが ある。これは わたしたちの せんさーの しつが よくない せい。なおすには、もっと よい せんさーが ひつようで、たとえば IR けんちきや ほーるこうか せんさー など。

## ~

## 2つめの げーとを たす

てーぷと ほいるで おなじ ことを くりかえして、1つめの げーとを つくろう。

![](/static/mb/projects/timing-gates/sensor2.jpg "2つの ほいる せんさー")

@boardname@ の ``GND`` と ``P1`` の ぴんに わにぐちぷらぐを つなごう。

![](/static/mb/projects/timing-gates/sensormicrobit2.jpg "せんさーと micro:bit")

## 2つめの げーとを けんちする

2つめの げーとは ぴん ``P1`` に つながって いるので、2つめの [``||input:on pin pressed||``](/reference/input/on-pin-pressed) いべんとを たして、
LEDの 2れつを ひょうじ するよ。

```blocks
basic.showLeds(`
        . . . . .
        . . . . .
        . . # . .
        . . . . .
        . . . . .
        `)
input.onPinPressed(TouchPin.P0, function () {
    basic.showLeds(`
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        `)
})
input.onPinPressed(TouchPin.P1, function () {
    basic.showLeds(`
        # . . . #
        # . . . #
        # . . . #
        # . . . #
        # . . . #
        `)
})
```
くるまを りょうほうの げーとの うえに ころがすと、1つめの げーとが はたらいて、つぎに 2つめが はたらくのが みえるよ。

https://youtu.be/N4bWQcu6yWs

## じかんを けいさんする

@boardname@ には、じかんを せいかくに はかる とけいが あるよ。それは、@boardname@ の でんげんが はいってからの びょうすうを はかるよ。 
それぞれの げーとが はたらいた じかんを、へんすう ``t0`` と ``t1`` に きろく するよ。 
``t1`` と ``t0`` の さを とって、げーとの あいだの じかんを けいさん するよ。

```blocks
let t0 = 0
let t1 = 0
basic.showLeds(`
        . . . . .
        . . . . .
        . . # . .
        . . . . .
        . . . . .
        `)
input.onPinPressed(TouchPin.P0, function () {
    t0 = control.eventTimestamp()
    basic.showLeds(`
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        # . . . .
        `)
})
input.onPinPressed(TouchPin.P1, function () {
    t1 = control.eventTimestamp()
    basic.showLeds(`
        # . . . #
        # . . . #
        # . . . #
        # . . . #
        # . . . #
        `)
    let d = t1 - t0
    basic.showNumber(d)
})
```

https://youtu.be/piyym_ux1EM

## そくどを けいさんする

げーとの あいだの きょりを はかって、にゅーとんの ほうそくを つかって、くるまの そくど（どれくらい はやいか）を けいさん しよう。

    v = d / t

これは じぶんで こーどを かいて みよう！
