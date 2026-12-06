# ことばあて！

## {はじめに @unplugged}

これはゆうめいな **Heads Up!** げーむのかんたんなりめいくです。ぷれいやーは @boardname@ をおでこにあてて、がめんにひょうじされるたんごをあてるのに30びょうあります。
あてがただしければ、ぷれいやーは @boardname@ をまえにかたむけますますぱすするには、うしろにかたむけます。

## {すてっぷ 1}

30びょうの ``||game:start a countdown||`` をするこーどをいれよう。

```blocks
game.startCountdown(30000)
```

## {すてっぷ 2}

あてるたんごのあたらしいはいれつをつくって、なまえを ``||arrays:wordList||`` にしよう。**はいれつ** は **こうどなきのう** のしたにあります。

```blocks
let wordList: string[] = []
wordList = ["PUPPY", "CLOCK", "NIGHT"]
game.startCountdown(30000)
```

## {すてっぷ 3}

@boardname@ の ``||input:logo||`` が ``||input:up||`` をむいているときにこーどをじっこうするいべんとをついかしよう。
これはあたらしいたんごをだすためのじぇすちゃーです。

```blocks
input.onGesture(Gesture.LogoUp, function () {
})
```

## {すてっぷ 4}

``||arrays:wordList||`` のこうもくには ``0`` から ``length - 1`` のばんごうがついています。
``||math:random||`` な ``||variables:index||`` をえらぶこーどをついかしよう。

```blocks
let wordList: string[] = []
let index = 0
input.onGesture(Gesture.LogoUp, function () {
    // @highlight
    index = randint(0, wordList.length - 1)
})
```

## {すてっぷ 5}

``||arrays:wordList||`` のなかの ``||variables:index||`` のばしょにはいっているこうもくのあたいを ``||basic:show||`` するこーどをついかしよう。

```blocks
let wordList: string[] = []
let index = 0
input.onGesture(Gesture.LogoUp, function () {
    index = randint(0, wordList.length - 1)
    // @highlight
    basic.showString(wordList[index])
})
```

## {すてっぷ 6}

@boardname@ の ``||input:screen||`` が ``||input:down||`` をむいているときにこーどをじっこうするいべんとをつかおう。
これはただしいあてのためのじぇすちゃーです。

```blocks
input.onGesture(Gesture.ScreenDown, function () {
})
```

## {すてっぷ 7}

``||game:score||`` にてんすうをくわえるこーどをいれよう。

```blocks
input.onGesture(Gesture.ScreenDown, function () {
    // @highlight
    game.addScore(1)
})
```

## {すてっぷ 8}

@boardname@ の ``||input:screen||`` が ``||input:up||`` をむいているときにこーどをじっこうする、もう1つのいべんとをついかしよう。
これはぱすのためのじぇすちゃーです。

```blocks
input.onGesture(Gesture.ScreenUp, function () {
})
```

## {すてっぷ 9}

ぱすのじぇすちゃーでは、ぷれいやーから ``||game:life||`` を1つとりのぞくこーどをついかしよう。

```blocks
input.onGesture(Gesture.ScreenUp, function () {
    // @highlight
    game.removeLife(1)
})
```
