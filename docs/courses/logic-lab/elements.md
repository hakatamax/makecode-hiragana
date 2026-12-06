# ぶーる ようそ

ぶーるだいすうでしきをつくるときも、ぷろぐらむでつかうときも、きほんのえんざんをつかってろんりじょうけんをくみあわせる、かんたんなしきとふくざつなしきのりょうほうをつくることになります。

## ひょうきほう

ぶーる (ろんり) しきは、すうがくのしきとおなじようなほうほうであらわされます。ただし、ぶーるしきのへんすうがもてるあたいは ``true`` か ``false`` の2つだけです。ろんりしきをつかうしきでは、とうごう ``=`` のひとしいりょうへんも ``true`` か ``false`` だけになります。

つぎのりすとは、ぶーるしきのへんすうとえんざんしのきほんのひょうきようそをしめしています:

* ``~A``: ``A`` のぎゃく (**NOT**)。``A`` が ``true`` のとき、``~A`` は ``false``
* ``A + B``: ``A`` **OR** ``B`` のあたい
* ``A · B``: ``A`` **AND** ``B`` のあたい
* ``A ⊕ B``: ``A`` と ``B`` のはいたてき OR (**XOR**) のあたい
* ``Q``: ろんりしきとひとしいけっか (しゅつりょく) のあたい

ろんりしきからえられるけっかのあたい ``Q`` は、つぎのようにしめされます:

``Q`` = ``A + B``

ろんりてきにひとしいしき (りょうへんがおなじけっかのあたいをもつ) をしめすしきは、つぎのようにみえます:

``~(A + B)`` = ``~A · ~B``

## ろんり えんざんし

すべてのぶーるしきは、じょうけんとえんざんしのくみあわせからうまれます。これらのえんざんしは、ここのじょうけんをつなぎあわせて、1つの ``true`` または ``false`` のじょうけんへとひょうかします。つがきほんのろんりえんざんこです。ぶーるだいすうとこーどのりょうほうでのつかいかたが、しんりあたいひょうといっしょにしめされています。

### こうとう

こうとうとは、けっかのあたいがじょうけんそのものとおなじといういみです。

``Q = A``

```block
let A = false
let Q = A
```

#### れい - おしたときに LEDを てんめつさせる

```blocks
let A = false
basic.forever(function () {
    A = input.buttonIsPressed(Button.A)
    if (A) {
        basic.showIcon(IconNames.Chessboard)
    } else {
        basic.clearScreen()
    }
    basic.pause(100)
})
```

#### しんりひょう

A | A
-|-
F | F
T | T

### NOT (ひてい)

NOT えんざんしは、ひてい、つまりぎゃくとよばれます。1つのろんりちをとり、はんたいのあたいにします。``true`` は ``false`` になり、``false`` は ``true`` になります。

``Q = ~A``

```block
let A = false
let Q = !(A)
```

#### れい - おされていないときに LEDを てんめつさせる

```blocks
let A = false
basic.forever(function () {
    A = input.buttonIsPressed(Button.A)
    if (!(A)) {
        basic.showIcon(IconNames.Chessboard)
    } else {
        basic.clearScreen()
    }
    basic.pause(100)
})
```

#### しんりひょう

A | ~A
-|-
F | T
T | F

### OR (ろんわ)

OR えんざんしは、1ついじょうのじょうけんが ``true`` のときに ``true`` になります。

``Q = A + B``

```block
let A = false
let B = false
let Q = A || B
```

#### れい - どちらかをおしたときに てんめつさせる

```blocks
let A = false
let B = false
basic.forever(function () {
    A = input.buttonIsPressed(Button.A)
    B = input.buttonIsPressed(Button.B)
    if (A || B) {
        basic.showIcon(IconNames.Chessboard)
    } else {
        basic.clearScreen()
    }
    basic.pause(100)
})
```

#### しんりひょう

A | B | A + B
-|-|-
F | F | F
T | F | T
F | T | T
T | T | T

### AND (ろんせつ)

AND えんざんしは、けっかが ``true`` になるために、すべてのじょうけんが ``true`` であることをもとめます。

``Q = A · B``

```block
let A = false
let B = false
let Q = A && B
```

#### れい - 2つともおしたときだけ てんめつさせる

```blocks
let A = false
let B = false
basic.forever(function () {
    A = input.buttonIsPressed(Button.A)
    B = input.buttonIsPressed(Button.B)
    if (A && B) {
        basic.showIcon(IconNames.Chessboard)
    } else {
        basic.clearScreen()
    }
    basic.pause(100)
})
```

#### しんりひょう

A | B | A · B
-|-|-
F | F | F
T | F | F
F | T | F
T | T | T

### XOR (はいれつてき OR) #xor

はいたてき OR (XOR) は、どちらかいっぽうのじょうけんだけがほんとうといういみです。りょうほうのじょうけんがどうじにほんとうにはなれません。XOR はぶーるだいすうではふつうですが、JavaScript にはえんざんしがありません。そのはたらきは、いくつかのかんたんなしきをくみあわせてつくることができます。

``Q = A ⊕ B``

```block
let A = false
let B = false
let Q = (A || B) && !(A && B)
```

#### れい - かたほうをおしたときに てんめつさせる

```blocks
let A = false
let B = false
basic.forever(function () {
    A = input.buttonIsPressed(Button.A)
    B = input.buttonIsPressed(Button.B)
    if ((A || B) && !(A && B)) {
        basic.showIcon(IconNames.Chessboard)
    } else {
        basic.clearScreen()
    }
    basic.pause(100)
})
```

#### しんりひょう

A | B | A ⊕ B
-|-|-
F | F | F
T | F | T
F | T | T
T | T | F
<br/>

## ~button /courses/logic-lab/explorer

つぎ: ろんりえくすぷろーらー

## ~
