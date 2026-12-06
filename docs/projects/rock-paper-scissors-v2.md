# じゃんけん V2

## {はじめに @unplugged}

![じゃんけんげーむの いらすと](/static/mb/projects/a4-motion-v2.png)

**micro:bit V2** のぶざーをつかって、おとのぼーなすがついかされた「Rock Paper Scissors」げーむをつくろう！

## {すてっぷ 1 @fullscreen}

わーくすぺーすの ``||input:on shake||`` ぶろっくをつかって、@boardname@ をふったときにこーどをじっこうしよう。

```blocks
input.onGesture(Gesture.Shake, function () {

})
```

## {すてっぷ 2 @fullscreen}

``hand`` というあたらしいへんすうをつくって、``||variables:set hand to||`` ぶろっくをふるいべんとのなかにおこう。

![へんすうの つくりかたを しめす あにめーしょん](/static/mb/projects/rock-paper-scissors/newvar.gif)

## {すてっぷ 3 @fullscreen}

``||math:pick random||`` ぶろっくをついかして、`1` から `3` のらんだむなすうじをえらんで、``hand`` というなまえのへんすうにいれよう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function () {
    hand = randint(1, 3)
})
```

のちのすてっぷでは、かのうなすうじ（`1`、`2`、`3`）のそれぞれがどくじのえとたいおうします。たいおうするすうじがえらばれたときに、そのえがLEDにひょうじされます。

## {すてっぷ 4 @fullscreen}

``||math:pick random||`` のしたに ``||logic:if||`` ぶろっくをおいて、``hand`` が ``1`` とひとしいかちぇっくしよう。かみのえをひょうじする ``||basic:show leds||`` ぶろっくをついかしよう。すうじの `1` はかみのあたいです。

![if ぶんの どらっぐの しかた](/static/mb/projects/rock-paper-scissors/if.gif)

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function () {
    hand = randint(1, 3)
    if (hand == 1) {
        basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
    }
})
```

## {すてっぷ 5 @fullscreen}

``||basic:show leds||`` ぶろっくのしたに ``||music:play sound||`` ぶろっくをおいて、かみのようなおとになるようへんしゅうしよう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function () {
    hand = randint(1, 3)
    if (hand == 1) {
        basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
        music.playSoundEffect(music.createSoundEffect(WaveShape.Noise, 4120, 1266, 255, 148, 500, SoundExpressionEffect.Warble, InterpolationCurve.Curve), SoundExpressionPlayMode.UntilDone)
    }
})
```

## {すてっぷ 6 @fullscreen}

しみゅれーたの **SHAKE** ぼたんをくりっくしよう。なんかいかためすと、がめんにかみのえがみえるはずだよ。

![@boardname@ しみゅれーたを ゆらす ところ](/static/mb/projects/rock-paper-scissors/rpsshake.gif)


## {すてっぷ 7 @fullscreen}

**(+)** ぼたんをくりっくして ``||logic:else||`` ふしをついかしよう。

![else くを たす ところ](/static/mb/projects/rock-paper-scissors/ifelse.gif)

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function () {
    hand = randint(1, 3)
    if (hand == 1) {
        basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
        music.playSoundEffect(music.createSoundEffect(WaveShape.Noise, 4120, 1266, 255, 148, 500, SoundExpressionEffect.Warble, InterpolationCurve.Curve), SoundExpressionPlayMode.UntilDone)
    } else {

    }
})
```

## {すてっぷ 8 @fullscreen}

``||logic:else||`` のなかに、``||basic:show leds||`` ぶろっくと ``||music:play sound||`` ぶろっくのりょうほうをいれよう。LEDをつかって **はさみ** のえをつくり、はさみのおとをつくろう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function () {
    hand = randint(1, 3)
    if (hand == 1) {
        basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
        music.playSoundEffect(music.createSoundEffect(WaveShape.Noise, 4120, 1266, 255, 148, 500, SoundExpressionEffect.Warble, InterpolationCurve.Curve), SoundExpressionPlayMode.UntilDone)
    } else {
        basic.showLeds(`
            # # . . #
            # # . # .
            . . # . .
            # # . # .
            # # . . #
            `)
        music.playSoundEffect(music.createSoundEffect(WaveShape.Sine, 4417, 1, 0, 255, 266, SoundExpressionEffect.Vibrato, InterpolationCurve.Linear), SoundExpressionPlayMode.UntilDone)
    }
})
```

## {すてっぷ 9 @fullscreen}

**(＋)** ぼたんをもういちどくりっくして ``||logic:else if||`` ふしをついかしよう。こんどは、``||logic:else if||`` のあいたばしょに ``||logic:hand = 2||`` のじょうけんぶろっくをついかしよう。``hand`` は `1`、`2`、`3` のどれかだけなので、これですべてのばあいをかばーできたよ！

![else if くを たす ところ](/static/mb/projects/rock-paper-scissors/ifelseif.gif)

## {すてっぷ 10 @fullscreen}

もう1つ ``||basic:show leds||`` ぶろっくと ``||music:play sound||`` ぶろっくをとって、``||logic:else if||`` のなかにいれよう。LEDでいわのえをつくり、いわのようなおとをつくろう。

```blocks
let hand = 0
input.onGesture(Gesture.Shake, function () {
    hand = randint(1, 3)
    if (hand == 1) {
        basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
        music.playSoundEffect(music.createSoundEffect(WaveShape.Noise, 4120, 1266, 255, 148, 500, SoundExpressionEffect.Warble, InterpolationCurve.Curve), SoundExpressionPlayMode.UntilDone)
    } else if (hand == 2) {
        basic.showLeds(`
            . . . . .
            . # # # .
            . # # # .
            . # # # .
            . . . . .
            `)
        music.playSoundEffect(music.createSoundEffect(WaveShape.Sine, 4417, 1, 0, 255, 266, SoundExpressionEffect.Vibrato, InterpolationCurve.Linear), SoundExpressionPlayMode.UntilDone)
    } else {
        basic.showLeds(`
            # # . . #
            # # . # .
            . . # . .
            # # . # .
            # # . . #
            `)
        music.playSoundEffect(music.createSoundEffect(WaveShape.Triangle, 1177, 4967, 0, 206, 266, SoundExpressionEffect.Tremolo, InterpolationCurve.Linear), SoundExpressionPlayMode.UntilDone)
    }
})
```

## {すてっぷ 11 @fullscreen}

しみゅれーたの **SHAKE** ぼたんをくりっくして、それぞれのえがひょうじされているかたしかめよう。

![@boardname@ しみゅれーたを ゆらす ところ](/static/mb/projects/rock-paper-scissors/rpssim3.gif)

## {すてっぷ 12 @fullscreen}

@boardname@ V2をもっていたら、``|Download|`` をくりっくして、あんないにしたがってこーどを
@boardname@ にいれよう。 

げーむのかんせいだよ！ ともだちをあつめて Rock Paper Scissors をあそぼう！

![@boardname@を てに もっている ところ](/static/mb/projects/rock-paper-scissors/hand.jpg)

```template
input.onGesture(Gesture.Shake, function() {})
```
