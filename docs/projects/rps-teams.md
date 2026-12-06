# ちーむじゃんけん

## ~avatar avatar

たくさんの にんで あそぶ じゃんけん！

## ~

https://youtu.be/8ztOmdZi5Pw
<br/>
じゃんけんは ふつう 2にんで あそぶ げーむだ…でも、もっと たくさんの にんでも できる！
2にんより おおくで あそぶ ときは、ちーむ げーむに なる: ぜんいんが どうじに ふって、
ぜん ぷれいやーの **ぐー**、**ぱー**、**ちょき** の かずが しゅうけいされる。
ちーむは、@boardname@ を ふって えらばれた どうぐに もとづいて じどうてきに つくられる。ふった のちに ぷれいやーが いちばん おおい ちーむが かちだ。

[じゃんけん げーむの きほんばーじょん](/projects/rock-paper-scissors) を もとに、
@boardname@ が ちーむの ぷれいやーの かずを かぞえて ひょうじするよう、こーどを へんこうしていく。
@boardname@ は **むせん** つうしんを つかって じぶんの じょうたいを おくり、ほかの ぼーどの じょうたいを うけとる。

はじめよう！

## はじめの ぶろっく

もとの げーむの こーどから はじめよう。きほんばーじょんは、``||input:on shake||`` いべんとで どうぐの うち 1つを えらび、あった あいこんを ひょうじする。したの こーどを みて、おもいだして みよう。

```blocks
let tool = 0
input.onGesture(Gesture.Shake, function() {
    tool = randint(0, 2)
    if (tool == 0) {
        basic.showIcon(IconNames.SmallSquare)
    } else if (tool == 1) {
        basic.showIcon(IconNames.Square)
    } else {
        basic.showIcon(IconNames.Scissors)
    }
});
```

## すてっぷ 1: ひょうじの りふぁくたりんぐ

**りふぁくたりんぐ** は、こーでぃんぐで つかう おもしろい ことばで、だいたい ``reorganizing`` という いみだ。この ばあいは、ぐー・ちょき・ぱーの あいこんを ひょうじする こーどを、それせんようの ``||basic:forever||`` るーぷへ いどうさせる。

```blocks
let tool = 0
input.onGesture(Gesture.Shake, function() {
    tool = randint(0, 2)
})

basic.forever(function() {
    if (tool == 0) {
        basic.showIcon(IconNames.SmallSquare)
    } else if (tool == 1) {
        basic.showIcon(IconNames.Square)
    } else {
        basic.showIcon(IconNames.Scissors)
    }
});
```

## すてっぷ 2: むせんで じょうたいを おくる

``tool`` の あたいを、``||basic:forever||`` るーぷのなかで ほかの @boardname@ へ むせんで おくる。むせん ぱけっとは とどくことも とどかないことも あるので、おくりつづけるのが よい。

むせん ぐるーぷも せっていし、ききの しりあるばんごう ( @boardname@ を いちいに しきべつする ばんごう) を そうしんする。これは あとで ひつように なるからだ。

```blocks
let tool = 0
input.onGesture(Gesture.Shake, function() {
    tool = randint(0, 2)
})

basic.forever(function() {
    radio.sendNumber(tool)
    if (tool == 0) {
        basic.showIcon(IconNames.SmallSquare)
    } else if (tool == 1) {
        basic.showIcon(IconNames.Square)
    } else {
        basic.showIcon(IconNames.Scissors)
    }
});
radio.setGroup(10)
radio.setTransmitSerialNumber(true)
```

## すてっぷ 3: ちーむの めんばーひょう

すべての ぷれいやーは、じぶんが えらんだ どうぐを ほかの ぷれいやーに ずっと ほうそうしている。
この じょうたいを うけとって かぞえる こーどを ついかしよう。

げんざいの ぷれいやーと おなじ ちーむの すべての ぷれいやーを ふくむ、**[Array](/types/array)** へんすうを ついかする。この はいれつは ``players`` と よばれ、ちーむの めいぼのような ものだ: じぶんと おなじ どうぐを つかっている @boardname@ の しりあるばんごうの りすとが ふくまれている。

```block
let players: number[] = [0]
```

## すてっぷ 4: めっせーじを うけとる (その 1)

``||radio:on radio received||`` いべんとでは、べつの @boardname@ から じょうたいを うけとる。この ぶろっくから ちょくせつ えられる ``receivedNumber`` の あたいを つかう。これで、どの どうぐが えらばれたか わかる。``||radio:on radio received||`` いべんとが はっせいした ときに うけとる ぱけっとには、ほかの じょうほうも ある。ぱけっとからは、どうぐの めっせーじを おくった @boardname@ の しりあるばんごうも つかいたい。

うけとった でーたから 3つの あたいを けいさんする:

* ``match`` - あいての @boardname@ の どうぐが じぶんの どうぐと おなじかどうかを しめす しんぎち
* ``player_index`` - はいれつの なかの、あいての ぼーどの しりあるばんごうの いち。はいれつに なければ `-1` になる
* ``found`` - @boardname@ の しりあるばんごうが ``players`` はいれつの いちぶかどうかを しめす しんぎち

```blocks
let match = false
let player_index = 0
let players: number[] = [0]
let tool = 0
let found = false
let serialNumber = 0;
radio.onReceivedNumber(function (receivedNumber) {
    serialNumber = radio.receivedPacket(RadioPacketProperty.SerialNumber)
    match = tool == receivedNumber
    player_index = players.indexOf(serialNumber)
    found = player_index >= 0
})
```

## すてっぷ 5: めっせーじを うけとる (その 2)

``match`` と ``found`` を みる ときに しょりしなければ ならない ばあいが 2つ ある:

* **もし** ``match`` が **あり**、ぷれいやーが りすとに ``not found`` なら、``players`` に **ついか** する
* **もし** ``match`` が **なく**、ぷれいやーが りすとに ``found`` なら、``players`` から **さくじょ** する

うえの 2つの るーるを、しりあるばんごうが ついかされたり さくじょされたりする 2つの ``||logic:if then||`` ぶんに かえる。

```blocks
let match = false
let player_index = 0
let players: number[] = [0]
let tool = 0
let found = false
let temp = 0
let serialNumber = 0;
radio.onReceivedNumber(function (receivedNumber) {
    serialNumber = radio.receivedPacket(RadioPacketProperty.SerialNumber)
    match = tool == receivedNumber
    player_index = players.indexOf(serialNumber)
    found = player_index >= 0
    if (match && !(found)) {
        players.push(serialNumber)
    }
    if (!(match) && found) {
        temp = players.removeAt(player_index)
    }
})
```

## すてっぷ 6: ちーむを りせっとする

ほかの ぷれいやーの だれかが げーむを はなれたら どうなる？その にんは じょうたいの ほうそうを やめるが、わたしたちの ぷれいやーの りすとには のこりつづける。この もんだいを さけるために、ふる たびに ``players`` はいれつを りせっとする:

```block
input.onGesture(Gesture.Shake, function() {
    let players: number[] = [0]
    let tool = randint(0, 2)
})
```

## すてっぷ 7: ちーむの すこあを みせる

ちーむの すこあは、その ちーむの ぷれいやーの かずだ…つまり、じつは ``players`` はいれつの ``length`` だ。``||basic:forever||`` るーぷに ``||basic:show number||`` ぶろっくを ついかして ひょうじしよう。

```block
let players: number[] = [0]
let tool = 0
basic.forever(function() {
    basic.showNumber(players.length)
})
```

## さいごの こーど

さあ、ぷろぐらむの ぶひんを ぜんぶ くっつける じかんだ。
すべての すてっぷを しんちょうに かくにんして、いろいろな きのうを くみたてよう。さいしゅうてきには、つぎのような
ぷろぐらむに なるはずだ。だうんろーどして、ともだちと あそぼう！

```blocks
let temp = 0
let found = false
let player_index = 0
let tool = 0
let match = false
let players: number[] = []
let serialNumber = 0;
radio.onReceivedNumber(function (receivedNumber) {
    serialNumber = radio.receivedPacket(RadioPacketProperty.SerialNumber)
    match = tool == receivedNumber
    player_index = players.indexOf(serialNumber)
    found = player_index >= 0
    if (match && !(found)) {
        players.push(serialNumber)
    }
    if (!(match) && found) {
        temp = players.removeAt(player_index)
    }
})
input.onGesture(Gesture.Shake, function() {
    players = [0]
    tool = randint(0, 2)
})
basic.forever(function() {
    radio.sendNumber(tool)
    if (tool == 0) {
        basic.showIcon(IconNames.SmallSquare)
    } else if (tool == 1) {
        basic.showIcon(IconNames.Square)
    } else {
        basic.showIcon(IconNames.Scissors)
    }
    basic.showNumber(players.length)
})
players = [0]
radio.setGroup(10)
radio.setTransmitSerialNumber(true)
```

```package
radio
```
