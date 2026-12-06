# プロジェクト: スクリーンセーバーかゲーム

LED、ざひょう、あかるさについていましっていることをつかって、じぶんのぷろじぇくとをさくせいしよう: すくりーんせーばーかげーむ。ぷろぐらむでざひょうをつかうほうほうをみつけるべきです。さらによいのは、へんすうをつかってざひょうをほぞんしこうしんすることです。

あなたのかだいはつぎをさくせいすることです:

* ぷろっと/ぷろっとかいじょぶろっくをつかった「すくりーんせーばー」あにめーしょん。がめんをぎょうごとにうめ、それぞれのまにいちじていししたり、らんだむなほしのせいざでうめたりできます。

– または –

* すぷらいとをつかってことなるおぶじぇくとの x ざひょうちと y ざひょうちをかんりするげーむ。

ぷろじぇくとは、すぷらいとのあたいをほぞんするためにへんすうをつかうかもしれません。すぷらいとは、がめんじょうの1つの LED としてのすぷらいとのいちをいっしょにせつめいする x ざひょうと y ざひょうをふくむとくべつなこうぞうです。

## スクリーンセーバー
1つのたいぷのぷろじぇくとはすくりーんせーばーです。むかし、こんぴゅーたーやてれびは、がめんにぶらうんかん (CRT) がめんをつかっていました。がめんのがらすがめんは、うらがわにけいこうたいがぬられていました。けいこうたいは、かんのはんたいがわのでんしじゅうからのでんしでぬられるとひかるぶっしつです。がめんのおなじりょういきがでんしのながれによってなんどもぬられる (またはれいきされる) と、そのぶぶんのがめんは、おなじがぞうがけいこうたいにえいきゅうにやきつけられて「ふりーず」することがありました。これは **やきつき** とよばれました。

つうじょう、ばんぐみがほうそうされていたり、だれかがこんぴゅーたーをせっきょくてきにつかっていたりすれば、がめんはじゅうぶんにひんぱんにへんかし、やきつきはもんだいになりませんでした。ぷろぐらまーは、がめんがあいどるじょうたいのときにじっこうされるあにめーしょんつきのでもがめんをさくせいすることをまなびました。きょうでは、ほぼすべてのこんぴゅーたーやてれびは LCD がめんをつかっており、やきつきのえいきょうをうけません。しかし、ほとんどのこんぴゅーたーのせっていぱねるには、すてきなぐらふぃっくすやあにめーしょんをみせるきかいとして、すくりーんせーばーがまだあります。

## プロジェクトに期待すること

ぷろじぇくとがこれらのしようをみたすことをかくにんしよう:

* 『ぷろっと』、『ぷろっとかいじょ』、『きりかえ』、『x y のてん』ぶろっくのことなるしゅるいのうちすくなくとも3つをつかい、なんらかのほうほうでざひょうをこうしんするためにへんすうをつかう
* ぷろっとされた LED をいみのあるほうほうでつかう
* ぷろぐらむはいとしたとうりにこんぱいるされじっこうされ、こーどにいみのあるこめんとをふくむ
* かかれたじゃーなるえんとりのふりかえりをていきょうする (ぷろじぇくとをかんりょうしたのちにはなします)

## プロジェクトのアイデア

### 花火スクリーンセーバー

このぷろじぇくとは、ぷろっと/ぷろっとかいじょぶろっくと for るーぷをつかって、がめんにたいしょうてきなでざいんをさくせいします。つぎのさんぷるこーどは、るーぷのいんでっくすへんすうがぞうかするにつれてげんしょうするへんすうをえるためにひきざんえんざんをつかいます。

```sim
basic.forever(() => {
    for (let x = 0; x <= 4; x++) {
        led.plot(x, 0)
        led.plot(0, 4 - x)
        led.plot(4 - x, 4)
        led.plot(4, x)
        basic.pause(50)
        led.unplot(x, 0)
        led.unplot(4 - x, 4)
        led.unplot(0, 4 - x)
        led.unplot(4, x)
        basic.pause(50)
    }
})
```

かいけつりんく: [はなびすくりーんせーばー](https://makecode.microbit.org/_97A6Ru6LELcP)

### カスケードスクリーンセーバー

このれいは、がめんをななめにかすけーどするこうかをさくせいします。あにめーしょんのはやさを1つのすうちをへんこうするだけでかんたんにへんこうできるようにするへんすう (speed) のしようにちゅういしよう。

```sim
let reverse = 0
let speed = 10
let inner = 0
let outer = 0
basic.forever(() => {
    for (let outer = 0; outer <= 4; outer++) {
        reverse = 4 - outer
        for (let inner = 0; inner <= 4; inner++) {
            led.plot(outer, reverse)
            basic.pause(speed)
            led.plot(reverse, outer)
            basic.pause(speed)
            led.plot(reverse - inner, reverse)
            basic.pause(speed)
            led.plot(reverse, reverse - inner)
            basic.pause(speed)
        }
    }
    for (let outer = 0; outer <= 4; outer++) {
        reverse = 4 - outer
        for (let inner = 0; inner <= 4; inner++) {
            led.unplot(outer, reverse)
            basic.pause(speed)
            led.unplot(reverse, outer)
            basic.pause(speed)
            led.unplot(reverse - inner, reverse)
            basic.pause(speed)
            led.unplot(reverse, reverse - inner)
            basic.pause(speed)
        }
    }
})
```

```blocks
let reverse = 0
let speed = 0
let inner = 0
let outer = 0
basic.forever(() => {
    for (let outer = 0; outer <= 4; outer++) {
        reverse = 4 - outer
        for (let inner = 0; inner <= 4; inner++) {
            led.plot(outer, reverse)
            basic.pause(speed)
            led.plot(reverse, outer)
            basic.pause(speed)
            led.plot(reverse - inner, reverse)
            basic.pause(speed)
            led.plot(reverse, reverse - inner)
            basic.pause(speed)
        }
    }
    for (let outer = 0; outer <= 4; outer++) {
        reverse = 4 - outer
        for (let inner = 0; inner <= 4; inner++) {
            led.unplot(outer, reverse)
            basic.pause(speed)
            led.unplot(reverse, outer)
            basic.pause(speed)
            led.unplot(reverse - inner, reverse)
            basic.pause(speed)
            led.unplot(reverse, reverse - inner)
            basic.pause(speed)
        }
    }
})
speed = 10
```

かいけつりんく: [かすけーど](https://makecode.microbit.org/_Y2TU9cgWz07m)

### ドッジボールゲーム

これは、1つのすぷらいと (どっじゃー) がべつのすぷらいと (ぼーる) をさけようとするどっじぼーるげーむです。A と B ぼたんをつかってどっじゃーをうごかし、がめんのうえからおちてくるぼーるをさけます。

```sim
let dodger: game.LedSprite = null
let ball: game.LedSprite = null
basic.forever(() => {
   if (dodger.isTouching(ball)) {
       game.gameOver()
   } else if (ball.get(LedSpriteProperty.Y) < 4) {
       ball.change(LedSpriteProperty.Y, 1)
       basic.pause(250)
   } else {
       game.addScore(1)
       ball.set(LedSpriteProperty.Y, 0)
       ball.set(LedSpriteProperty.X, randint(0, 5))
   }
})
input.onButtonPressed(Button.A, () => {
   if (dodger.get(LedSpriteProperty.X) > 0) {
       dodger.change(LedSpriteProperty.X, -1)
   }
})
input.onButtonPressed(Button.B, () => {
   if (dodger.get(LedSpriteProperty.X) < 4) {
       dodger.change(LedSpriteProperty.X, 1)
   }
})
ball = game.createSprite(randint(0, 5), 0)
dodger = game.createSprite(2, 4)
game.setScore(0)
```

かんせいしたどっじぼーるぷろぐらむはこちらです。

```blocks
let dodger: game.LedSprite = null
let ball: game.LedSprite = null
basic.forever(() => {
   if (dodger.isTouching(ball)) {
       game.gameOver()
   } else if (ball.get(LedSpriteProperty.Y) < 4) {
       ball.change(LedSpriteProperty.Y, 1)
       basic.pause(250)
   } else {
       game.addScore(1)
       ball.set(LedSpriteProperty.Y, 0)
       ball.set(LedSpriteProperty.X, randint(0, 5))
   }
})
input.onButtonPressed(Button.A, () => {
   if (dodger.get(LedSpriteProperty.X) > 0) {
       dodger.change(LedSpriteProperty.X, -1)
   }
})
input.onButtonPressed(Button.B, () => {
   if (dodger.get(LedSpriteProperty.X) < 4) {
       dodger.change(LedSpriteProperty.X, 1)
   }
})
ball = game.createSprite(randint(0, 5), 0)
dodger = game.createSprite(2, 4)
game.setScore(0)
```
かいけつりんく: [どっじぼーるげーむ](https://makecode.microbit.org/_E9b733huX2DP)

## ジャーナル記入

やく150〜300ごのみじかいじゃーなるのふりかえりをかき、つぎのてんにこたえよう:

* すくりーんせーばーをしましたか? げーむ? なにかちがうこと? どのようにきめましたか?
* げーむをしたばあい、げーむのもくてきはなんですか?
* ぷろじぇくとはざひょうをどのようにつかっていますか?
* ぷろじぇくとでほこりにおもうことをせつめいしよう。
* このぷろぐらむのせっけいかていでこんなんだったてんをせつめいし、どのようにかいけつしたかをせつめいしよう。
* べーたてすたーはどんなふぃーどばっくをあたえてくれましたか? それはせっけいのかいぜんにどのようにやくたちましたか?
* MakeCode ぷろぐらむをこうかいし、りんくをふくめよう。	 
