# じゃんけん

## {はじめに @unplugged}

![じゃんけんげーむの いらすと](/static/mb/projects/a4-motion.png)

micro:bitを **Rock Paper Scissors** げーむにかえて、ともだちとあそぼう！

## {すてっぷ 1}

まず、てのなかにいわかかみかはさみがあるかをきろくするへんすうをつくるひつようがあります。へんすうはあたいをいれるようきです。つーるぼっくすの ``||variables:Variables||`` かてごりをくりっくしよう。**へんすうをつくる** ぼたんをくりっくしよう。あたらしいへんすうに "hand" というなまえをつけて、Okをくりっくしよう。

![へんすうの つくりかたを しめす あにめーしょん](/static/mb/projects/rock-paper-scissors/newvar.gif)

## {すてっぷ 2}

つーるぼっくすの ``||variables:Variables||`` かてごりをもういちどくりっくしよう。あたらしいぶろっくがあらわれているのにきづくはずだよ。``||variables:set hand||`` ぶろっくを ``||input:on shake||`` ぶろっくのなかにどらっぐしよう。micro:bit をふる 👋 と、Rock Paper Scissorsげーむをはじめます。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = 0
})
```

## {すてっぷ 3}

つーるぼっくすの ``||math:Math||`` かてごりをくりっくしよう。``||math:pick random||`` ぶろっくをどらっぐして、すうじの0のかわりに ``||variables:set hand||`` ぶろっくのなかにいれよう。これで micro:bit をふると、handへんすうには1から3のらんだむなすうじがいります。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
})
```

## {すてっぷ 4}

つーるぼっくすの ``||logic:Logic||`` かてごりをくりっくしよう。``||logic:if true then else||`` ぶろっくをわーくすぺーすにひきだして、``||variables:set hand||`` ぶろっくのしたの ``||input:on shake||`` ぶろっくのなかにいれよう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (true) {
    	
    } else {
    	
    }
})
```

## {すてっぷ 5}

``||logic:Logic||`` かてごりから、``||logic:0 = 0||`` ひかくぶろっくをどらっぐして、**true** のかわりに ``||logic:if true then else||`` ぶろっくのなかにいれよう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (0 == 0) {
    	
    } else {
    	
    }
})
```

## {すてっぷ 6}

つーるぼっくすの ``||variables:Variables||`` かてごりをくりっくしよう。``||variables:hand||`` ぶろっくをひきだして、``||logic:0 = 0||`` ひかくぶろっくのなかのさいしょの **0** のかわりにいれよう。ひかくぶろっくの2つめの0をくりっくして **1** にかえよう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (hand == 1) {
    	
    } else {
    	
    }
})
```

## {すてっぷ 7}

つーるぼっくすの ``||basic:Basic||`` かてごりをくりっくしよう。``||basic:show icon||`` ぶろっくをひきだして、``||logic:if hand = 1 then||`` のしたにいれよう。``||basic:show icon||`` ぶろっくで、はーとのあいこんをくりっくして、かわりにちーさいしかくのあいこんをえらんで 💎 いわをあらわそう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (hand == 1) {
    	basic.showIcon(IconNames.SmallSquare)
    } else {
    	
    }
})
```

## {すてっぷ 8}

``||logic:if then else||`` ぶろっくのいちばんしたで、ぷらす **'+'** きごうをくりっくしよう。するとこーどがひろがって ``||logic:else if||`` ふしがいります。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (hand == 1) {
    	basic.showIcon(IconNames.SmallSquare)
    } else if (false) {
    	
    } else {
    	
    }
})
```

## {すてっぷ 9}

``||logic:Logic||`` かてごりから、``||logic:0 = 0||`` ひかくぶろっくをどらっぐして、``||logic:else if||`` ふしのよこのあいたばしょにいれよう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (hand == 1) {
    	basic.showIcon(IconNames.SmallSquare)
    } else if (0 == 0) {
    	
    } else {
    	
    }
})
```

## {すてっぷ 10}

``||variables:Variables||`` かてごりから、``||variables:hand||`` ぶろっくをどらっぐして、``||logic:0 = 0||`` ひかくぶろっくのなかのさいしょの **0** のかわりにいれよう。ひかくぶろっくの2つめの0をくりっくして **2** にかえよう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (hand == 1) {
    	basic.showIcon(IconNames.SmallSquare)
    } else if (hand == 2) {
    	
    } else {
    	
    }
})
```

## {すてっぷ 11}

``||basic:Basic||`` かてごりから、``||basic:show icon||`` ぶろっくをひきだして、``||logic:else if hand = 2 then||`` のしたにいれよう。``||basic:show icon||`` ぶろっくで、はーとのあいこんをくりっくして、かわりにおおきいしかくのあいこんをえらんで 📃 かみをあらわそう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (hand == 1) {
    	basic.showIcon(IconNames.SmallSquare)
    } else if (hand == 2) {
    	basic.showIcon(IconNames.Square)
    } else {
    	
    }
})
```

## {すてっぷ 12}

こんどはさいごのじょうけんをあつかおう - handへんすうが1（いわ）も2（かみ）ももっていないなら、3（✂️ はさみ）にちがいない！ ``||basic:Basic||`` かてごりから、もう1つ ``||basic:show icon||`` ぶろっくをひきだして、``||logic:else||`` のしたのさいごのあきにいれよう。``||basic:show icon||`` ぶろっくで、はーとのあいこんをくりっくして、はさみのあいこんをえらぼう。

```blocks
let hand = 0;
input.onGesture(Gesture.Shake, function() {
    hand = randint(1, 3)
    if (hand == 1) {
    	basic.showIcon(IconNames.SmallSquare)
    } else if (hand == 2) {
    	basic.showIcon(IconNames.Square)
    } else {
    	basic.showIcon(IconNames.Scissors)
    }
})
```

## {すてっぷ 13}

こーどをてすとしよう！ がめんのmicro:bitしみゅれーたのしろい **SHAKE** ぼたんをおすか、しみゅれーたのうえでかーそるをすばやくさゆうにうごかしてみよう。いわ、かみ、はさみのあいこんがらんだむにあらわれるかな？  ⭐ よくできました！ ⭐

![@boardname@ しみゅれーたを ゆらす ところ](/static/mb/projects/rock-paper-scissors/rpssim3.gif)

## {すてっぷ 14}

@boardname@ のきかいをもっていたら、こんぴゅーたにつないで ``|Download|`` ぼたんをくりっくしよう。あんないのとうりにこーどを @boardname@ におくろう。こーどがだうんろーどできたら、micro:bitにでんちぱっくをつけて、べつの micro:bit かにんげんに Rock Paper Scissors げーむでちょうせんしよう！

![@boardname@を てに もっている ところ](/static/mb/projects/rock-paper-scissors/hand.jpg)

## {すてっぷ 15}

もっとすすもう - Rock Paper Scissorsげーむに 🎵 おんがく 🎵 ぶろっくをついかして、ちがうこうかおんをだしてみよう。おんがくぶろっくのなかには、さいせいに micro:bit v2 のきかいがひつようなものもあります。

```blocks
let hand = 0
input.onGesture(Gesture.Shake, function () {
    hand = randint(1, 3)
    if (hand == 1) {
        basic.showIcon(IconNames.SmallSquare)
        music.play(music.builtinPlayableSoundEffect(soundExpression.giggle), music.PlaybackMode.UntilDone)
    } else if (hand == 2) {
        basic.showIcon(IconNames.Square)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    } else {
        basic.showIcon(IconNames.Scissors)
        music.play(music.createSoundExpression(WaveShape.Square, 1600, 1, 255, 0, 300, SoundExpressionEffect.None, InterpolationCurve.Curve), music.PlaybackMode.UntilDone)
    }
})
```

```blockconfig.global
randint(1, 3)
```

```template
input.onGesture(Gesture.Shake, function() {})
```
