# ほっとぽてと

## {はじめに @unplugged}

このげーむでは、らんだむなびょうすうのかうんとだうんでたいまーをはじめます。たいまーがきれるとげーむはおわり、ぽてとをもっているにんのまけです！
ちゅーとりあるは [MakeCode YouTubeちゃんねる](https://youtu.be/xLEy1B_gWKY) でみよう。

## {すてっぷ 1}

``||input:button A is pressed||`` のときにこーどをじっこうするいべんとをついかしよう。

```blocks
input.onButtonPressed(Button.A, function () {
})
```

## {すてっぷ 2}

``||variables:timer||`` へんすうをつくって、それを
``5`` と ``15`` のまの ``||math:random value||`` に ``||variables:set||`` しよう。

``||variables:timer||`` のあたいは、だれかがぽてとをもったままつかまるまでののこりびょうすうをあらわします。

```blocks
let timer = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    timer = randint(5, 15)
})
```

## {すてっぷ 3}

げーむがはじまったことを ``||basic:show||`` するこーどをついかしよう。

```blocks
let timer = 0
input.onButtonPressed(Button.A, function () {
    timer = randint(5, 15)
    // @highlight
    basic.showIcon(IconNames.Chessboard)
})
```

## {すてっぷ 4}

こーどをくりかえするーぷ ``||loops:while||``  ``||variables:timer||`` ``||logic:is positive||`` をいれよう。`timer` がまいなすになると、げーむはおわります。


```blocks
let timer = 0
input.onButtonPressed(Button.A, function () {
    timer = randint(5, 15)
    basic.showIcon(IconNames.Chessboard)
    // @highlight
    while (timer > 0) {
    }
})
```

## {すてっぷ 5}

``||loops:while||`` るーぷのなかで、1びょうの ``||basic:pause||`` ごとにたいまーを ``||variables:decrease||`` するこーどをついかしよう。

```blocks
let timer = 0
input.onButtonPressed(Button.A, function () {
    timer = randint(5, 15)
    basic.showIcon(IconNames.Chessboard)
    while (timer > 0) {
        // @highlight
        timer += -1
        // @highlight
        basic.pause(1000)
    }
})
```

## {すてっぷ 6}

``||loops:while||`` るーぷが **おわったのち** に、げーむがおわったことを ``||basic:show||`` するこーどをついかしよう。

```blocks
let timer = 0
input.onButtonPressed(Button.A, function () {
    timer = randint(5, 15)
    basic.showIcon(IconNames.Chessboard)
    while (timer > 0) {
        timer += -1
        basic.pause(1000)
    }
    // @highlight
    basic.showIcon(IconNames.Skull)
})
```

## {すてっぷ 7}

`|Download|` でこーどを @boardname@ におくって、ぽてとにはりつけて、ともだちとげーむをあそぼう！

```template
//
```