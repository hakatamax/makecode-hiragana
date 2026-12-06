# ぷろぐらむできる ろんり

ろんりげーとは、はんどうたいざいりょうのうえでとらんじすたーをつなぎあわせてつくられ、しゅうせきかいろをつくります。はんどうたいのうぇはー、つまりちっぷには、でじたるじょうほうをよんだり、ほぞんしたり、けいさんしたり、そうしんしたりするためにいっしょにはたらく、ことなるしゅるいのそうちをつくるたくさんのろんりげーとがはいっています。

ほとんどのしゅうせきかいろは、せいぞうされたじてんで、ろんりげーとのとくていのはいちをふくんでいます。そのぶつりてき・かがくてきせいしつのため、いちぶのはんどうたいでは、そうちがせいぞうされたあとでげーとどうしのつながりをかえることができます。ぷろぐらみんぐぴんにとくべつなでんあつをかけることで、げーとのちゅうもんとうりのはいちをしゅうせきかいろに「ぷろぐらむ」することができます。このたねのはんどうたいは、_ぷろぐらまぶるろんりでばいす (PLD)_ とよばれるでんしぶひんのなかまのいちぶです。たくさんのことなるしゅるいがあります。いちどだけぷろぐらむできるものもあれば、もとのげーとはいちをけして、あたらしいものをなんどもぷろぐらむできるものもあります。

@boardname@ をつかって、じぶんの PLD をつくることができます。でじたるぴんがろんりかいろのにゅうりょくです。わたしたちがぷろぐらむするろんりげーとは、ぴんからよみとるでじたるにゅうりょくをくみあわせる、こーどのなかのろんりしきです。しきのけっかは、でじたるしゅつりょくぴんにかきこまれます。

## ぼーど PLD

ぼーどを PLD としてつかうぶつりてきなかんがえかたは、このようになります:

![Board with to logic inputs and one output](/static/courses/logic-lab/pld/mbit-pld.png)

`A` と `B` のろんりにゅうりょくは、でじたるにゅうりょくぴんにつながっています。けっかのしゅつりょく `Q` は、でじたるしゅつりょくぴんにつながっています。にゅうりょくとしゅつりょくにつかうでじたるぴんをいくつかえらぶことで、ぼーどを PLD としていっぱんてきにあらわすことができます。わたしたちのぷろぐらまぶるろんりのためにつかいます。

![Generic PLD representation](/static/courses/logic-lab/pld/generic-pld.png)

ぴんをこーどで「つなぐ」ことで、かそうのろんりげーとをぷろぐらむし、ぼーどを PLD のようにふるまいわせることができます。ふくすうのぴんともっとおおくのこーどがあれば、くみあわせろんりかいろをつくることさえできます。

![Gates inside the PLD diagram](/static/courses/logic-lab/pld/not-and-or.png)



## ぷろぐらむできる NOT げーと

**NOT** げーとは、にゅうりょくのろんりちをとり、しゅつりょくではんてんさせます。これは、にゅうりょくに **P0** ぴんだけをつかうたんいつにゅうりょくげーとです。

![NOT gate with pin assignments](/static/courses/logic-lab/pld/not-gate-pins.png)

**NOT** げーとは、つぎのずにしめすようにわにくちてすとくりっぷではいせんされます。しゅつりょくくりっぷは **P2** ぴんにつながっています。

![NOT gate wiring diagram](/static/courses/logic-lab/pld/not-gate-pld.png)

**NOT** げーとをぷろぐらむするすくりぷとは、``||pins:digital read pin||`` のろんりてきなぎゃくを、``||pins:digital write pin||`` でしゅつりょくぴんにかきこむだけのものです。

```block
if (pins.digitalReadPin(DigitalPin.P0) > 0) {
    pins.digitalWritePin(DigitalPin.P2, 0)
} else {
    pins.digitalWritePin(DigitalPin.P2, 1)
}
```

## ぷろぐらむできる OR げーと

**OR** げーとは2つのにゅうりょくをうけとり、どちらかのにゅうりょくが ``true`` のときにしゅつりょくを ``true`` にします。**P0** と **P1** ぴんがにゅうりょくです。

![OR gate with pin assignments](/static/courses/logic-lab/pld/or-gate-pins.png)

**OR** げーとは、このずにしめすようにわにくちてすとくりっぷではいせんされます。しゅつりょくくりっぷは **P2** ぴんにつながっています。

![OR gate wiring diagram](/static/courses/logic-lab/pld/or-gate-pld.png)

**OR** げーとをぷろぐらむするすくりぷとは、2つの ``||pins:digital read pin||`` ぶろっくを ``||logic:or||`` でひょうかし、けっかを ``||pins:digital write pin||`` でしゅつりょくぴんにかきこむものです。

```block
if ((pins.digitalReadPin(DigitalPin.P0) > 0) || pins.digitalReadPin(DigitalPin.P1) > 0) {
    pins.digitalWritePin(DigitalPin.P2, 1)
} else {
    pins.digitalWritePin(DigitalPin.P2, 0)
}
```

## ぷろぐらむできる AND げーと

**AND** げーとは2つのにゅうりょくをうけとり、りょうほうのにゅうりょくが ``true`` のときにしゅつりょくを ``true`` にします。**P0** と **P1** ぴんがにゅうりょくです。

![AND gate with pin assignments](/static/courses/logic-lab/pld/and-gate-pins.png)

**AND** げーとは、つぎのずにしめすようにわにくちてすとくりっぷではいせんされます。しゅつりょくぴんは **A2** ぴんにつながっています。

![AND gate wiring diagram](/static/courses/logic-lab/pld/and-gate-pld.png)

**AND** げーとのすくりぷとは、2つの ``||pins:digital read pin||`` ぶろっくを ``||logic:and||`` でひょうかし、けっかを ``||pins:digital write pin||`` でしゅつりょくぴんにかきこむものです。

```block
if ((pins.digitalReadPin(DigitalPin.P0) > 0) && pins.digitalReadPin(DigitalPin.P1) > 0) {
    pins.digitalWritePin(DigitalPin.P2, 1)
} else {
    pins.digitalWritePin(DigitalPin.P2, 0)
}
```

## くみあわせ ろんり

ぼーどをぷろぐらむして、2つのにゅうりょくではたらくふくすうのろんりげーとをもたせることができます。うえの3つのろんりげーとすくりぷとを1つの ``||loops:forever||`` るーぷにくみあわせるだけです。@boardname@ ようのかくちょうこねくたーをもっているなら、ろんりしすてむのためにふくすうのしゅつりょくをぷろぐらむできます。ついかのにゅうりょくぴんを1つ、かんさつぴんとしてつかって、くみあわせろんりのしゅつりょくをてすとすることもできます。ことなるしゅつりょくはかんさつぴんにふぃーどばっくするので、かんさつぴんはそれらのろんりれべるをみることができます。ふくすうげーとしすてむのかいろずがこれです。

![micro:bit NOT, AND, OR gate PLD](/static/courses/logic-lab/pld/not-and-or-pld.png)

わたしたちのふくすうげーと PLD のくみあわせろんりは、このようにぷろぐらむされます:

```blocks
let A = false
let B = false
basic.forever(function () {
    A = pins.digitalReadPin(DigitalPin.P0) > 0
    B = pins.digitalReadPin(DigitalPin.P1) > 0

    if (A) {
        pins.digitalWritePin(DigitalPin.P2, 0)
    } else {
        pins.digitalWritePin(DigitalPin.P2, 1)
    }
    if (A || B) {
        pins.digitalWritePin(DigitalPin.P3, 1)
    } else {
        pins.digitalWritePin(DigitalPin.P3, 0)
    }
    if (A && B) {
        pins.digitalWritePin(DigitalPin.P4, 1)
    } else {
        pins.digitalWritePin(DigitalPin.P4, 0)
    }
    basic.pause(100)
})
```

### ろんり おぶざーばー

わたしたちの PLD のしゅつりょくをみるかんたんなほうほうとして、**P6** ぴんをろんりかんさつにゅうりょくとしてつかい、``true`` のしゅつりょくちにはもじ ``T`` を、``false`` にはもじ ``F`` をひょうじできます。

```blocks
basic.forever(function () {
if (pins.digitalReadPin(DigitalPin.P6) > 0) {
        basic.showString("T")
    } else {
        basic.showString("F")
    }
    basic.pause(100)
})
```

### にゅうりょく てすと

**P0** と **P1** ぴんのわにくちくりっぷりーどのもういっぽうのはじを、**GND** か **3V** のどちらかにつなぐことで、ことなるにゅうりょくのくみあわせをてすとできます。**GND** ぴんは ``false`` のにゅうりょくちをつくり、**3V** は ``true`` のにゅうりょくちをつくります。

@boardname@ ようのかくちょうこねくたーをもっているなら、くみあわせろんりすくりぷととろんりかんさつこーどをつかって、かくしゅつりょくをかくにんできます。かんさつぴん **P6** につながったわにくちくりっぷりーどのもういっぽうのはじを、しゅつりょく **P2**、**P3**、**P4** のそれぞれにうごかして、それらのぴんにぷろぐらむされたろんりえんざんのけっかをみてみましょう。

@boardname@ だけをもっているなら、かくろんりげーとのすくりぷとだけをつかって、かくろんりかんすうをてすとできます。すくりぷとを ``||loops:forever||`` るーぷのなかにいれて、かく ``||pins:digital write pin||`` ののちに、ろんりのもじをいれた ``||basic:show string||`` ぶろっくをおくだけです。

これが **NOT** げーとのこーどです:

```blocks
basic.forever(function() {
    if (pins.digitalReadPin(DigitalPin.P0) > 0) {
        pins.digitalWritePin(DigitalPin.P2, 0)
        basic.showString("F")
    } else {
        pins.digitalWritePin(DigitalPin.P2, 1)
        basic.showString("T")
    }
    basic.pause(100)
})
```

#### NOT しんりひょう

れいとして、ぴんでんあつつきの **NOT** えんざんのしんりあたいひょうがこれです:

P0 | P2 | ひょうじ
-|-|-
GND | 3V | ``[basic.showString("T")]``
3V | GND | ``[basic.showString("F")]``
<br/>

にゅうりょくのてすとせつぞくをして、**OR** と **AND** のしゅつりょくのけっかをかくにんしてきろくしましょう。

#### OR しんりひょう

P0 | P1 | P3 | ひょうじ
-|-|-|-
GND | GND | ? | ?
GND | 3V | ? | ?
3V | GND | ? | ?
3V | 3V | ? | ?

#### AND しんりひょう

P0 | P1 | P4 | ひょうじ
-|-|-|-
GND | GND | ? | ?
GND | 3V | ? | ?
3V | GND | ? | ?
3V | 3V | ? | ?

### XOR でばいす

まえにまなんだように、**XOR** げーとえんざんは、ほかのいくつかのげーとからつくられます。けっかの `Q` は、こーどのなかでこのしきからつくられました:

```block
let A = false
let B = false
let Q = (!A && B) || (A && !B)
```

**XOR** げーとを、くみあわせろんりでばいすとしてぷろぐらむしてつくります。こんどは、@boardname@ ぜんたいがぷろぐらむされた **XOR** げーとだといいましょう。 

![XOR symbol with board image](/static/courses/logic-lab/pld/xor-mbit.png)

**P0** と **P1** をにゅうりょくぴん、**P2** をしゅつりょくぴんとしてつかった **OR** げーととおなじはいせんずをつかいましょう。

![XOR gate wiring diagram](/static/courses/logic-lab/pld/xor-gate-pld.png)

こんかいのろんりげーとすくりぷとはすこしちがいます。**XOR** のしきをつくるのをかんたんにするために、にゅうりょくとしゅつりょくのあたいにへんすうをわりあてます。 

```blocks
let A = false
let B = false
basic.forever(function () {
    A = pins.digitalReadPin(DigitalPin.P0) > 0
    B = pins.digitalReadPin(DigitalPin.P1) > 0
    if (!(A) && B || A && !(B)) {
        pins.digitalWritePin(DigitalPin.P2, 1)
        basic.showString("T")
    } else {
        pins.digitalWritePin(DigitalPin.P2, 0)
        basic.showString("F")
    }
    basic.pause(100)
})
```

**XOR** しんりあたいひょうにしたがって **P0** と **P1** のにゅうりょくをつなぎ、おもてのしゅつりょくとけっかがあうかどうかみてみましょう。

P0 | P1 | P2 | ひょうじ
-|-|-|-
GND | GND | GND | ``[basic.showString("F")]``
GND | 3V | 3V | ``[basic.showString("T")]``
3V | GND |  3V | ``[basic.showString("T")]``
3V | 3V | GND | ``[basic.showString("F")]``
