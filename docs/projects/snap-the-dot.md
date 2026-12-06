# どっときゃっち

## はじめに @unplugged

どっときゃっちはぎのうのげーむで、ぷれいやーはどっとががめんのちゅうおうについたちょうどそのときに **A** をおさなければなりません。

このちゅーとりあるでは、げーむえんじんのつかいかたをしめします。

## すぷらいと へんすうを つくる

あたらしいへんすう `sprite` をつくろう。``||variables:set sprite to||`` をわーくすぺーすの ``||basic:on start||`` のなかにどらっぐしよう。 

```blocks
let sprite = 0
```
## すぷらいとを つくる

``||game:create sprite||`` ぶろっくをひきだして、`0` のかわりに ``||variables:set sprite to||`` のなかにいれよう。すぷらいとはがめんのうえをうごける1つのぴくせるです。うごきのほうこうといっしょに ``x`` と ``y`` のいちをもっています。

```blocks
let sprite = game.createSprite(2, 2)
```

## どっとを うごかす

すぷらいとはちゅうおうからはじめてみぎをむいています。``||basic:forever||`` のなかに ``||game:move||`` ぶろっくをいれてうごかそう。みぎにうごくけれどはねかえらないことにきづくよね。

```blocks
let sprite = game.createSprite(2, 2)
basic.forever(function () {
    sprite.move(1)
})
```

## はねかえる

``||game:if on edge, bounce||`` ぶろっくをとって、すぷらいとががめんのはじではねかえるようにしよう。また、``||basic:pause||`` ぶろっくをついかして、すぷらいとをおそくしよう。

```blocks
let sprite = game.createSprite(2, 2)
basic.forever(function () {
    sprite.move(1)
    sprite.ifOnEdgeBounce()
    basic.pause(100)
})
```

## てすとして だうんろーど

しみゅれーたをつかっていちばんよいはやさをみつけよう。@boardname@ をもっていたら、``|Download|`` をおしてきかいでためそう。

## ぼたんの あつかい

**A** がおされたとき、すぷらいとがちゅうおうにあるかどうかをてすとします。

``||input:on button pressed||`` ぶろっくをつかって **A** ぼたんをあつかおう。``||logic:if||`` ぶろっくをいれて、``||game:x||`` が `2` とひとしいかてすとしよう。

```blocks
let sprite = game.createSprite(2, 2)
input.onButtonPressed(Button.A, function () {
    if (sprite.get(LedSpriteProperty.X) == 2) {
    } else {
    }
})
basic.forever(function () {
    sprite.move(1)
    sprite.ifOnEdgeBounce()
    basic.pause(100)
})
```

## てんすうと げーむおーばー

さいごに、``||game:add score||`` と ``||game:game over||`` ぶろっくをひきだして、せいこう（すぷらいとがちゅうおうにある）としっぱい（すぷらいとがちゅうおうにない）のりょうほうにたいおうしよう。

```blocks
let sprite = game.createSprite(2, 2)
input.onButtonPressed(Button.A, function () {
    if (sprite.get(LedSpriteProperty.X) == 2) {
        game.addScore(1)
    } else {
        game.gameOver()
    }
})
basic.forever(function () {
    sprite.move(1)
    sprite.ifOnEdgeBounce()
    basic.pause(100)
})
```

## てすとして だうんろーど

げーむのかんせいだよ！ @boardname@ をもっていたら、``|Download|`` をおしてきかいでためそう。
