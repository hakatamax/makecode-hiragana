# ほたる

## ~ avatar

@boardname@ を ほたるに かえよう。

## ~

https://youtu.be/ZGvtnE1Wy6U

## ほたるは どうやって どうきするの？

http://ncase.me/fireflies/ に いって、ほたるの どうき げんしょうについて よんでみよう。

## ほたるを こーどしよう

ふくすうの @boardname@ を つかって、かそうの ほたるを つくりたい (かく @boardname@ が ほたるの やくわりを する)。
きじの じゅうような ぽいんとを いくつか かくにんしよう:

### 「ほたるは それぞれ じぶんの なかに とけいを もっている…」

この ばあいの とけいは かうんたーのような ものだ。だから、まず ``clock`` へんすうを ぷろぐらむに ついかすることから はじめよう。

```block
// the clock ticker
let clock = 1
```

### 「…そして とけいが 『12じ』を うつたびに、ぴかっと ひかる。」

``||basic:forever||`` るーぷを つかって、とけいを ふやす こーどを くりかえすことが できる。
とけいが 「しょうご」に たっしたら (しょうごは `8` としよう)、がめんを みじかく てんとうさせる (げーむの すこあ あにめーしょんを つかって)

```block
// the clock ticker
let clock = 0
basic.forever(function () {
    // if clock "hits noon", flash the screen
    if (clock >= 8) {
        // flash
        game.addScore(1)
        // wait for 2 ticks
        basic.pause(200)
        // reset the clock
        clock = 0
    } else {
        // just wait a bit
        basic.pause(100)
        // increment the clock
        clock += 1
    }
})
```

### ちかくの ほたるが ひかったら、じぶんの とけいを すこし すすめる

@boardname@ は、となりの @boardname@ に むせん めっせーじを おくることが できる。これらの めっせーじを つかって、ひかりの 「てんめつ」を さいげんできる。 

ほたるが てんめつすると、``||radio:radio send number||`` を つかって むせんで すうじも おくる:

```block
// the clock ticker
let clock = 0
basic.forever(function () {
    // if clock "hits noon", flash the screen
    if (clock >= 8) {
        // notify neighbors
        radio.sendNumber(0)
        // flash
        game.addScore(1)
        // wait for 2 ticks
        basic.pause(200)
        // reset the clock
        clock = 0
    } else {
        // just wait a bit
        basic.pause(100)
        // increment the clock
        clock += 1
    }
})
```

ほたるが むせん ぱけっとを うけとり、
**かつ** ぱけっとを そうしんしていない とき、
じぶんの とけいを 1つ すすめる:

```block
// the clock ticker
let clock = 0
radio.onReceivedNumber(function (receivedNumber) {
    // advance clock to catch up neighbors
    if (clock < 8) {
        clock += 1
    }
})
```

## ぜんぶ くみあわせよう

https://youtu.be/XzZeB4yYnEw

この ぷろぐらむを、みつけられる だけ たくさんの @boardname@ に だうんろーどして、くらい ところで ためしてみよう！

**めも:** ほたるが どの ぐるーぷで つうしんするか していできるよう、``||radio:radio set group||`` ぶろっくを ついかしてある。 

```blocks
// the clock ticker
let clock = 0
radio.onReceivedNumber(function (receivedNumber) {
    // advance clock to catch up neighbors
    clock += 1
})
basic.forever(function () {
    // if clock hits noon, flash the screen
    if (clock >= 8) {
        // notify neighbors
        radio.sendNumber(0)
        // flash
        game.addScore(1)
        // wait for 2 ticks
        basic.pause(200)
        // reset the clock
        clock = 0
    } else {
        // just wait a bit
        basic.pause(100)
        // increment the clock
        clock += 1
    }
})
radio.setTransmitPower(1)
radio.setGroup(12)
```

```package
radio
```