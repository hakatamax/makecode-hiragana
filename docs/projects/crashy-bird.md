# くらっしーばーど

## ~avatar avatar

Flappy Birdげーむのたのしさが、Crashy Birdとして @boardname@ にやってくる！

## ~

これは @boardname@ ようの Flappy Bird げーむのかんたんなはんです。もくてきは、みぎにうごきつづけるとぶとりを、しょうがいぶつのくのかんをとうしてみちびくことです。ぷれいやーがしょうがいぶつにふれるとまけです。このちゅーとりあるのもくてきは、げーむすぷらいと、はいれつ、るーぷのきほんをおしえることです。

## すてっぷ 1: とりを げーむに たす

まず、**げーむ** めにゅーからとりのすぷらいとをついかして、てんめつさせよう。

```blocks
let bird: game.LedSprite = null
bird = game.createSprite(0, 2)
bird.set(LedSpriteProperty.Blink, 300)
```

## すてっぷ 2: とりを とばす

げーむのうごきのこーどをつくるまえに、まずうごきまわるためのそうさをついかしよう。**A** ぼたんをおすとうえに、**B** ぼたんをおすとしたにいくようにしてとりをそうさします。

```blocks
let bird: game.LedSprite = null

input.onButtonPressed(Button.A, function () {
    bird.change(LedSpriteProperty.Y, -1)
})
input.onButtonPressed(Button.B, function () {
    bird.change(LedSpriteProperty.Y, 1)
})
```

## すてっぷ 3: しょうがいぶつを つくる

ここからものごとがおもしろくなりはじめます。しょうがいぶつをらんだむにつくります。すべてのしょうがいぶつをはいれつのなかにたもちます。すべてのしょうがいぶつには、とりがとんでとうるためのあなが1つあります。

まず、すべてのしょうがいぶつすぷらいとをいれる `obstacles` というはいれつをつくろう。

```blocks
let obstacles: game.LedSprite[] = []
```

こんどは、4つのすぷらいとと1つのらんだむなあなからなるたてのしょうがいぶつをつくろう。
`emptyObstacleY` というあたらしいへんすうをつくろう。``||math:pick random||`` をつかって、`0` から `4` のらんだむなすうじをつくって、`emptyObstacleY` のなかにいれよう。

``||loops:for||`` るーぷをつかって、`0` から `4` までくりかえそう。`emptyObstacleY` とひとしくないざひょうごとに、しょうがいぶつすぷらいとをつくって `obstacles` はいれつのさいごについかしよう。

```blocks
let emptyObstacleY = 0
let obstacles: game.LedSprite[] = []

emptyObstacleY = randint(0, 4)
for (let index = 0; index <= 4; index++) {
    if (index != emptyObstacleY) {
        obstacles.push(game.createSprite(4, index))
    }
}
```

これで、@boardname@ をさいきどうするたびに、じどうでつくられるちがうたてのしょうがいぶつがみえるはずだよ。

つづけるまえに、しょうがいぶつがらんだむにつくられていることと、とりがじょうげにうごいていることをたしかめよう。

```blocks
let emptyObstacleY = 0
let obstacles: game.LedSprite[] = []
let bird: game.LedSprite = null

bird = game.createSprite(0, 2)
bird.set(LedSpriteProperty.Blink, 300)

emptyObstacleY = randint(0, 4)
for (let index = 0; index <= 4; index++) {
    if (index != emptyObstacleY) {
        obstacles.push(game.createSprite(4, index))
    }
}

input.onButtonPressed(Button.A, function () {
    bird.change(LedSpriteProperty.Y, -1)
})

input.onButtonPressed(Button.B, function () {
    bird.change(LedSpriteProperty.Y, 1)
})
```

## すてっぷ 4: しょうがいぶつを うごかす

``||for element||`` るーぷをつかってかくしょうがいぶつにあくせすし（`obstacles` はいれつを _くりかえし_ しょりし）、`obstacle` の `X` ざひょうを1へらします。
``||value||`` ぶろっくをみぎくりっくして ``||obstacle||`` というなまえにかえます
; それから、その ``||obstacle||`` ぶろっくを、``||game:change x||`` ぶろっくのなかの ``||sprite||`` のうえにどらっぐします。

```blocks
let obstacles: game.LedSprite[] = []

basic.forever(function () {
    for (let obstacle of obstacles) {
        obstacle.change(LedSpriteProperty.X, -1)
    }
    basic.pause(1000)
})
```

しょうがいぶつはまいびょうひだりにむかってうごくはずです。

## すてっぷ 5: しょうがいぶつを けす

いちばんひだりのすみについたらしょうがいぶつをけそう。すべてのしょうがいぶつをくりかえししょりして、`X` ざひょうが `0` とひとしいしょうがいぶつすぷらいとをさくじょし、``obstacles`` はいれつからとりのぞこう。

```blocks
let obstacles: game.LedSprite[] = []

basic.forever(function () {
    while (obstacles.length > 0 && obstacles[0].get(LedSpriteProperty.X) == 0) {
        obstacles.removeAt(0).delete()
    }

    for (let obstacle of obstacles) {
        obstacle.change(LedSpriteProperty.X, -1)
    }
    basic.pause(1000)
})
```

## すてっぷ 6: しょうがいぶつを もっと つくる

いまのところ、こーどはたてのしょうがいぶつを1つだけつくります。しょうがいぶつをつくるこーどを ``||basic:forever||`` るーぷのなかにいれて、しょうがいぶつをどんどんつくりつづけるようにするひつようがあります。

```blocks
let emptyObstacleY = 0
let obstacles: game.LedSprite[] = []

basic.forever(function () {
    while (obstacles.length > 0 && obstacles[0].get(LedSpriteProperty.X) == 0) {
        obstacles.removeAt(0).delete()
    }

    for (let obstacle of obstacles) {
        obstacle.change(LedSpriteProperty.X, -1)
    }
    emptyObstacleY = randint(0, 4)
    for (let index = 0; index <= 4; index++) {
        if (index != emptyObstacleY) {
            obstacles.push(game.createSprite(4, index))
        }
    }
    basic.pause(1000)
})
```

いまやがめんはうごくしょうがいぶつでいっぱいです。つくられるしょうがいぶつのまにすきまをつくろう。`ticks` へんすうをどうにゅうして、``||basic:forever||`` るーぷがなんかいくりかえしたかをかぞえ、`ticks` が3でわりきれるときだけしょうがいぶつをつくるようにしよう。

```blocks
let ticks = 0
let emptyObstacleY = 0
let obstacles: game.LedSprite[] = []

basic.forever(function () {
    while (obstacles.length > 0 && obstacles[0].get(LedSpriteProperty.X) == 0) {
        obstacles.removeAt(0).delete()
    }

    for (let obstacle of obstacles) {
        obstacle.change(LedSpriteProperty.X, -1)
    }
    if (ticks % 3 == 0) {
        emptyObstacleY = randint(0, 4)
        for (let index = 0; index <= 4; index++) {
            if (index != emptyObstacleY) {
                obstacles.push(game.createSprite(4, index))
            }
        }
    }
    ticks += 1
    basic.pause(1000)
})
```

## すてっぷ 7: げーむおーばー

いまのところ、とりがしょうがいぶつにあたってもなにもおこりません。`obstacles` はいれつをくりかえししょりして、しょうがいぶつすぷらいとのざひょうがとりのざひょうとひとしいものがあるかちぇっくして、これをなおそう。

```blocks
let bird: game.LedSprite = null
let ticks = 0
let emptyObstacleY = 0
let obstacles: game.LedSprite[] = []

basic.forever(function () {
    while (obstacles.length > 0 && obstacles[0].get(LedSpriteProperty.X) == 0) {
        obstacles.removeAt(0).delete()
    }

    for (let obstacle of obstacles) {
        obstacle.change(LedSpriteProperty.X, -1)
    }
    if (ticks % 3 == 0) {
        emptyObstacleY = randint(0, 4)
        for (let index = 0; index <= 4; index++) {
            if (index != emptyObstacleY) {
                obstacles.push(game.createSprite(4, index))
            }
        }
    }

    for (let obstacle of obstacles) {
        if (obstacle.get(LedSpriteProperty.X) == bird.get(LedSpriteProperty.X) && obstacle.get(LedSpriteProperty.Y) == bird.get(LedSpriteProperty.Y)) {
            game.gameOver()
        }
    }

    ticks += 1
    basic.pause(1000)
})
```

## さいごの こーど

```blocks
let ticks = 0
let emptyObstacleY = 0
let obstacles: game.LedSprite[] = []
let index = 0
let bird: game.LedSprite = null
input.onButtonPressed(Button.A, function () {
    bird.change(LedSpriteProperty.Y, -1)
})
input.onButtonPressed(Button.B, function () {
    bird.change(LedSpriteProperty.Y, 1)
})
index = 0
obstacles = []
bird = game.createSprite(0, 2)
bird.set(LedSpriteProperty.Blink, 300)
basic.forever(function () {
    while (obstacles.length > 0 && obstacles[0].get(LedSpriteProperty.X) == 0) {
        obstacles.removeAt(0).delete()
    }
    for (let obstacle2 of obstacles) {
        obstacle2.change(LedSpriteProperty.X, -1)
    }
    if (ticks % 3 == 0) {
        emptyObstacleY = randint(0, 4)
        for (let index2 = 0; index2 <= 4; index2++) {
            if (index2 != emptyObstacleY) {
                obstacles.push(game.createSprite(4, index2))
            }
        }
    }
    for (let obstacle3 of obstacles) {
        if (obstacle3.get(LedSpriteProperty.X) == bird.get(LedSpriteProperty.X) && obstacle3.get(LedSpriteProperty.Y) == bird.get(LedSpriteProperty.Y)) {
            game.gameOver()
        }
    }
    ticks += 1
    basic.pause(1000)
})
```

## れんしゅうもんだい

げーむについかできるきのうがほかにもあります：

1. Crashy Birdげーむのてんすうをかぞえてひょうじしよう。
2. しょうがいぶつをつうかするたびに、しょうがいぶつがはやくうごくようにしよう。

## つくったひとについて

このぷろじぇくとは [Karolis Vycius](https://www.linkedin.com/in/vycius/) がつくりました。もとの Flappy Bird げーむは [Dong Nguyen](https://en.wikipedia.org/wiki/Flappy_Bird) がかいはつしました。
