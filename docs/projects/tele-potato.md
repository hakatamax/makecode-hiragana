# てれぽてと

## @description ゆうめいな 「ほっとぽてと」げーむの @boardname@ ばん

## ~ avatar

じゃがいもを ながく もちすぎないで。げーむに まけちゃうかも！

## ~

![てれぽーとする じゃがいも](/static/mb/projects/tele-potato.png)

「ほっとぽてと」げーむを しってる？たいまーが かうんとだうんする かん、じゃがいもを なげあって、
たいまーが おわった ときに もっていた にんが まける…。すごく たのしいよ。

この ぷろじぇくとでは、にたような げーむを つくるが、かわりに **かそうの じゃがいも** と @boardname@ の むせんを つかう。

## てれぽーとする じゃがいも？

ほんものの とけいが かうんとだうんする かん、ほんものの じゃがいもを まわす かわりに、@boardname@ の かんで **すうじを おくる** ことに する。それには ``||radio:Radio||`` ぶろっくを つかう。これらは、@boardname@ の あんてなを つかって、まわりの でんわや がじぇっとと おなじように、むせんしゅうはすうしんごうで でーたを おくる。

![むせんで じゃがいもを おくっている ところ](/static/mb/projects/tele-potato/radio-potato.jpg)

では、すうじが じゃがいもを あらわすとは どういう ことだろう？わたしたちは、じゃがいもと いっしょに なげられる **すうじとして** とけいを **もでるか** する ひつようが ある。そうすることで、むせんを つかって げーむを あそぶことが できる。では、この じゃがいもとけいの なにが とくべつなのだろう？じかんとともに へっていき、0 に なると なるのだ。

ものごとを はあくするために、**potato** という へんすうを よういしよう:

* **potato** の あたいが ぷらすなら、ぷれいやーは potato を もっていて、**potato** へんすうは **のこりじかん** を あらわす
* **potato** の あたいが 0 に なったら、げーむ おわり
* **potato** の あたいが まいなすなら、ぷれいやーの てには potato が ない という こと

![じゃがいもの あらわしかたの ず](/static/mb/projects/tele-potato/model.jpg)

じゃがいもが なにか わかったので、つぎは ゆーざーの そうさを かんがえよう。ゆーざーは つぎのようにして げーむを あそぶ:

* ``A+B`` ぼたんを おして げーむを はじめ、さいしょの じゃがいもを おくる
* じゃがいもを うけとると、がめんに なにかの えが ひょうじされる
* ぷれいやーが @boardname@ を ふると、じゃがいもを ほかの ぷれいやーに おくる

## こーどを かきはじめよう！

### しょきか

potato へんすうを つくって、``||basic:on start||`` の なかで `-1` に しょきかすることから はじめよう。potato の あたいが まいなすだと、potato を **もっていない** という いみだったね。ぷれいやーが めっせーじを うけとれるよう、[``||radio:radio set group||``](/reference/radio/set-group) を つかう。

```blocks
let potato = -1
radio.setGroup(1)
```

### げーむを はじめる

げーむを はじめるには、``A+B`` ぼたんの おうかに はんのうして、**potato** へんすうに ぷらすの すうじを だいにゅうする。
げーむを よそくしにくく するために、``||math:pick random||`` ぶろっくを つかって `10` から `20` の まの あたいを せいせいする。

```blocks
let potato = 0
input.onButtonPressed(Button.AB, function () {
    potato = randint(10, 20)
})
```

### じゃがいもを おくる

じゃがいもを おくるのは、@boardname@ を ふって おこなう。**potato** へんすうが ぷらすなら、
じゃがいもを もっているので おくることが できる。おくった のちは、もう もっていないので **potato** へんすうを `-1` に せっていする。

```blocks
let potato = 0
input.onGesture(Gesture.Shake, function () {
    if (potato > 0) {
        radio.sendNumber(potato)
        potato = -1
    }
})
```

### じゃがいもを うけとる

じゃがいもを うけとるのは [``||radio:on received number||``](/reference/radio/on-received-number) ぶろっくで おこなう。
**receivedNumber** は じゃがいもを あらわし、**potato** へんすうに ほぞんされる。

```blocks
let potato = 0
radio.onReceivedNumber(function (receivedNumber) {
    potato = receivedNumber
})
```

### とけいを きざむ

とけいを きざませるのは ``||loops:forever||`` るーぷで おこなう。

* **potato** が `0` と ひとしい (``potato == 0``) とき、どかーん！まけだ！
* **potato** へんすうが まいなす (``potato < 0``) の ときは、potato を もっていないので がめんを けす。
* **potato** へんすうが ぷらす (``potato > 0``) の ときは、じゃがいもの えを ひょうじして へんすうを `1` へらす。

```blocks
let potato = 0
basic.forever(function () {
    if (potato == 0) {
        basic.showIcon(IconNames.Skull)
    }
    if (potato < 0) {
        basic.clearScreen()
    }
    if (potato > 0) {
        basic.showIcon(IconNames.Chessboard)
        potato += -1
    }
})
```

### げーむの じかんだ！

@boardname@ を 2つ いじょう よういして、こーどを それぞれに だうんろーどしよう。1にんの ぷれいやーが ``A+B`` を おして げーむを はじめ、さいしょの じゃがいもを うけとろう。こううんを いのる！

## ぜんぶの そーす

```blocks
let potato = 0
radio.onReceivedNumber(function (receivedNumber) {
    potato = receivedNumber
})
input.onGesture(Gesture.Shake, function () {
    if (potato > 0) {
        radio.sendNumber(potato)
        potato = -1
    }
})
input.onButtonPressed(Button.AB, function () {
    potato = randint(10, 20)
})
radio.setGroup(1)
potato = -1
basic.forever(function () {
    if (potato == 0) {
        basic.showIcon(IconNames.Skull)
    }
    if (potato < 0) {
        basic.clearScreen()
    }
    if (potato > 0) {
        basic.showIcon(IconNames.Chessboard)
        potato += -1
    }
})
```

```package
radio
```