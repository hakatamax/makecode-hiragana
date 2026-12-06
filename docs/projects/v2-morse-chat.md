# もーるすちゃっと

## {すかいに であう @unplugged}

🐷 ぶたのすかいにあおう！ すかいは __*もーるすしんごう*__ でしかおはなしできないんだ。

でもだいじょうぶ、おとのでる @boardname@ をつかえばすかいとおはなしできるよ 👋

![Morse chat banner message](/static/mb/projects/morse-chat.png)

## {じゅんび}

もーるすしんごうのめっせーじをおくるしくみをつくることからはじめよう。

~hint もーるすしんごうってなに？ 🤷🏽

---

もーるすしんごうは、てん（みじかいしんごう）とせん（ながいしんごう）でできたもじのしくみだよ。めっせーじ
**"Hi there!"** はもーるすしんごうで **".... ..  - .... . .-. . -.-.--"** になるよ。

hint~

■ ``||radio:Radio||`` かてごりから ``||radio:radio set group [1]||`` をとって、からっぽの ``||basic:on start||`` こんてなのなかにいれよう。ぐるーぷIDは `1` のままでも、ちがうものにかえてもいいよ（むせんぐるーぷIDは、おはなしするちゃんねるのばんごうのようなものだよ）。  
■ つーるぼっくすの ``||input:Input||`` かてごりから ``||input:on logo [pressed]||`` こんてなをわーくすぺーすにどらっぐしよう。  
■ ``||radio:Radio||`` かてごりから ``||radio:radio send number [0]||`` をとって、からっぽの ``||input:on logo [pressed]||`` こんてなのなかにはめよう。

```blocks
radio.setGroup(1)
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    radio.sendNumber(0)
})
```

## {ちがう めっせーじを おくる その1}

■ ``||input:Input||`` から **もう1つ** ``||input:on logo [pressed]||`` こんてなをとって、わーくすぺーすについかしよう。  
💡 このこんてなは、べつのこんてなといっちしているのではいいろになっているよ。それをかえよう！  
■ はいいろになった ``||input(noclick):on logo [pressed]||`` こんてなの **``pressed``** どろっぷだうんをくりっくして、``||input(noclick):long pressed||`` にせっていしよう。

```blocks
radio.setGroup(1)
// @highlight
input.onLogoEvent(TouchButtonEvent.LongPressed, function () {
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    radio.sendNumber(0)
})
```

## {ちがう めっせーじを おくる その2}

■ ``||radio:Radio||`` かてごりから ``||radio:radio send number [0]||`` ぶろっくをとって、からっぽの ``||input(noclick):on logo [long pressed]||`` こんてなのなかにはめよう。  
■ すうじを ``1`` にせっていしよう。

```blocks
radio.setGroup(1)
input.onLogoEvent(TouchButtonEvent.LongPressed, function () {
    // @highlight
    radio.sendNumber(1)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    radio.sendNumber(0)
})
```

## {ちがう めっせーじを うけとる}

すかいにただしいめっせーじがとどくように、[__*もし〜なら / でなければ*__](#ifthenelse "しんぎのじょうけんがほんとうのときとちがうときで、ちがうこーどをじっこうする") のじょうけんぶんをつかおう。

■ ``||radio:Radio||`` から ``||radio:on radio received [receivedNumber]||`` こんてなをみつけて、わーくすぺーすについかしよう。  
■ ``||logic:Logic||`` から ``||logic:if <true> then / else||`` ぶんをとって、**あたらしい** ``||radio(noclick):on radio received [receivedNumber]||`` こんてなのなかにはめよう。  
■ ``||logic:Logic||`` かてごりにもどって ``||logic:<[0] [=] [0]>||`` をとり、``||logic(noclick):if <true> then / else||`` ぶんの ``||logic(noclick):<true>||`` ひきすうの **かわりに** くりっくしていれよう。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    // @highlight
    if (0 == 0) {
    	
    } else {
    	
    }
})
```

## {にゅうりょくで じょうけんづけ}

■ ``||radio:on radio received [receivedNumber]||`` こんてなから **``receivedNumber``** にゅうりょくをとって、こぴーをひきだそう。  
■ **``receivedNumber``** のこぴーをつかって、``||logic(noclick):<[0] [=] [0]>||`` の **ひだりがわ** の ``[0]`` といれかえよう。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    // @highlight
    if (receivedNumber == 0) {
    	
    } else {
    	
    }
})
```

## {めっせーじを みせる その1}

■ ろごがなげししされたらせんをひょうじしたいよね。``||basic:Basic||`` から ``||basic:show leds||`` をとって、``||logic(noclick):if then / else||`` ぶんのからっぽの **したのこんてな** にはめよう。  
■ LEDをよこに3つつけて、せんにしよう: -

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
    } else {
        // @highlight
        basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
    }
})
```

## {おとを ならす その1}

■ ``||music:Music||`` かてごりから ``||music:play tone [Middle C] for [1 beat] [until done]||`` ぶろっくをとって、``||logic(noclick):if then / else||`` ぶんの **したのこんてな** の **さいご** にはめよう。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
    } else {
        basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
        // @highlight
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    }
})
```

## {めっせーじを みせる その2}

■ ろごがおされたらてんをひょうじしたいよね。``||basic:Basic||`` から、もう1つ ``||basic:show leds||`` をとって、``||logic(noclick):if then / else||`` ぶんの **うえのこんてな** にはめよう。  
■ LEDを1つつけて、てんにしよう: .

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        // @highlight
        basic.showLeds(`
            . . . . .
            . . . . .
            . . # . .
            . . . . .
            . . . . .
            `)
    } else {
        basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    }
})
```

## {おとを ならす その2}

■ ``||music:Music||`` かてごりから、もう1つ ``||music:play tone [Middle C] for [1 beat] [until done]||`` ぶろっくをとって、``||logic(noclick):if then / else||`` ぶんの **うえのこんてな** の **さいご** にはめよう。  
■ てんはせんよりみじかいよね！ おとが ``1/4 beat`` のながさでなるようにせっていしよう。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        basic.showLeds(`
            . . . . .
            . . . . .
            . . # . .
            . . . . .
            . . . . .
            `)
        // @highlight
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)
    } else {
        basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
    }
})
```

## {がめんを けす}

■ ``||basic:Basic||`` から ``||basic:clear screen||`` をみつけて、``||radio(noclick):on radio received [receivedNumber]||`` こんてなの **いちばんした** にはめよう。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        basic.showLeds(`
            . . . . .
            . . . . .
            . . # . .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)

    } else {
        basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)

    }
    // @highlight
    basic.clearScreen()
})
```

## {しみゅれーたで てすと - つなごう！}

つくったものをてすとしよう。おとをおんにするのをわすれないでね！

■ しみゅれーたの @boardname@ のうえにあるきんの **micro:bitろご** にさわってみよう。2つめの @boardname@ があらわれるのにきづくよね。これはすかいの @boardname@ だよ 🐖  
💡 がめんがちーさすぎると、みえないかもしれないよ。

```blocks
radio.setGroup(1)
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        basic.showLeds(`
            . . . . .
            . . . . .
            . . # . .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)

    } else {
        basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)

    }
    basic.clearScreen()
})
input.onLogoEvent(TouchButtonEvent.LongPressed, function () {
    radio.sendNumber(1)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    radio.sendNumber(0)
})
```

## {しみゅれーたで てすと - めっせーじを おくろう}

■ ろごにもういちどさわって、すかいにめっせーじをおくろう 🐖  
**おす** とてんがおくれるよ。  
**なげしし**（3つかぞえて！）するとせんがおくれるよ。  
■ おとのでる @boardname@ がふくすうあったら（うえに **ぴかぴかのきんのろご** があるもの）、このこーどをだうんろーどしてためしてみよう！

```blocks
radio.setGroup(1)
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        basic.showLeds(`
            . . . . .
            . . . . .
            . . # . .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)

    } else {
        basic.showLeds(`
            . . . . .
            . . . . .
            . # # # .
            . . . . .
            . . . . .
            `)
        music.play(music.tonePlayable(262, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)

    }
    basic.clearScreen()
})
input.onLogoEvent(TouchButtonEvent.LongPressed, function () {
    radio.sendNumber(1)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    radio.sendNumber(0)
})
```
