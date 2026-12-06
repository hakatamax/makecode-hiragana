# 7びょう

## {はじめに @unplugged}

**ちょうど** 7びょうたったらぼたんをおすのがこのげーむのもくひょうです！

![7びょうの すとっぷうぉっちを みる micro:bit](/static/mb/projects/7-seconds.png)

このげーむは [ぱんけーきをひっくりかえすげーむ](https://www.elecfreaks.com/blog/post/flipping-pancakes-microbit-game.html) からはっそうをえています。

## {すてっぷ 1}

ぷれいやーはぼたん **A** をおしてたいまーをはじめます。``||input:button A is pressed||`` のときにこーどをじっこうします。

```blocks
input.onButtonPressed(Button.A, function () {
	
})
```

## {すてっぷ 2}

ぼたんがおされたじかんをおぼえておくひつようがあります。そうすればあとでけいかじかんをけいさんできます。
``||input:running time||`` を ``||variables:start||`` へんすうにいれるこーどをついかしよう。

```blocks
let start = 0
input.onButtonPressed(Button.A, function () {
    // @highlight
    start = input.runningTime()
})
```

## {すてっぷ 3}

たいまーがはじまったことがわかるように、がめんになにかひょうじしよう...

```blocks
let start = 0
input.onButtonPressed(Button.A, function () {
    start = input.runningTime()
    // @highlight
    basic.showIcon(IconNames.Chessboard)
})
```

## {すてっぷ 4}

ぷれいやーはぼたん **B** をおしてたいまーをとめます。``||input:button B is pressed||`` のときにこーどをじっこうするこーどをついかしよう。

```blocks
input.onButtonPressed(Button.B, function () {
	
})
```

## {すてっぷ 5}

けいかじかんを ``||input:running time||`` ``||math:minus||`` ``||variables:start||`` としてけいさんして、あたらしいへんすう ``||variables:elapsed||`` にいれよう。

```blocks
let start = 0
let elapsed = 0
input.onButtonPressed(Button.B, function () {
    // @highlight
    elapsed = input.runningTime() - start
})
```

## {すてっぷ 6}

げーむの ``||variables:score||`` を、7びょう（7000みりびょう）から ``||variables:elapsed||`` じかんの ``||math:difference||`` の ``||math:absolute value||`` としてけいさんしよう。

```blocks
let start = 0
let elapsed = 0
let score = 0
input.onButtonPressed(Button.B, function () {
    elapsed = input.runningTime() - start
    // @highlight
    score = Math.abs(elapsed - 7000)
})
```

## {すてっぷ 7}

てんすうをがめんにひょうじしたら、げーむのかんせいだよ！

```blocks
let start = 0
let elapsed = 0
let score = 0
input.onButtonPressed(Button.B, function () {
    elapsed = input.runningTime() - start
    score = Math.abs(elapsed - 7000)
    // @highlight
    basic.showNumber(score)
})
```

```template
input.onButtonPressed(Button.A, function () {})
```
