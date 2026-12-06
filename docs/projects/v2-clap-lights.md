# てびょうしらいと

## {はじめに @unplugged}

あたらしい @boardname@ には、おとをかんじとるためのまいくがついているよ 🎤

てびょうし 👏 で @boardname@ のらいとをつけたりけしたりするほうほうをまなぼう！

![Clap lights banner message](/static/mb/projects/clap-lights.png)

## {おとの にゅうりょくの じゅんび}

■ ``||input:Input||`` かてごりから ``||input:on [loud] sound||`` こんてなをみつけて、わーくすぺーすについかしよう。

```blocks
// @highlight
input.onSound(DetectedSound.Loud, function () {

})
```

## {lightsOn へんすうを つくる}

まず [__*へんすう*__](#variable "かわるかもしれないじょうほうをいれておくもの") をつくって、@boardname@ のらいとがついているかきえているかをおぼえておこう。

■ ``||variables:Variables||`` かてごりで ``へんすうをついかする...`` をくりっくして、``lightsOn`` というなまえのへんすうをつくろう。

## {LEDを みせる その1}

このすてっぷでは [__*もし〜なら / でなければ*__](#ifthenelse "しんぎのじょうけんがほんとうのときとちがうときで、ちがうこーどをじっこうする") のぶんをつかうよ。

■ ``||logic:Logic||`` かてごりから ``||logic:if <true> then / else||`` ぶろっくをとって、``||input(noclick):on [loud] sound||`` こんてなのなかにはめよう。  
■ ``||variables:Variables||`` かてごりをみてみよう。あたらしい ``||variables:lightsOn||`` へんすうをみつけて、``||logic(noclick):if <true> then / else||`` ぶんの ``||logic(noclick):<true>||`` のあたいの **かわり** にはめよう。

```blocks
let lightsOn = 0
input.onSound(DetectedSound.Loud, function () {
    // @highlight
    if (lightsOn) {
    	
    } else {
    	
    }
})
```

## {LEDを みせる その2}

■ ``||basic:Basic||`` から ``||basic:show leds||`` をとって、``||logic(noclick):if then / else||`` ぶんの **うえのこんてな** にはめよう。  
■ らいとをすきなもようにせっていしよう！  
💡 ひんとでは、そとがわのらいとをぜんぶつけることにしたよ。じゆうにじぶんのでざいんをつくってね 🎨

```blocks
let lightsOn = 0
input.onSound(DetectedSound.Loud, function () {
    if (lightsOn) {
        // @highlight
    	basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
    } else {
    }
})
```

## {がめんを けす}

■ ``||basic:Basic||`` から ``||basic:clear screen||`` をみつけて、``||logic(noclick):if then / else||`` のぶぶんの **したのこんてな** にはめよう。  
💡 こうすると、``lightsOn`` が ``true`` で **ない** ときにひょうじがきえるよ。

```blocks
let lightsOn = 0
input.onSound(DetectedSound.Loud, function () {
    if (lightsOn) {
    	basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
    } else {
        // @highlight
    	basic.clearScreen()
    }
})
```

## {lightsOn へんすうを せっていする}

でんきのすいっちをきりかえるように、てをたたくたびにへんすう ``lightsOn`` をまえと **はんたい** に **ひっくりかえし** たいよね。

■ ``||variables:Variables||`` から ``||variables:set [lightsOn] to [0]||`` をみつけて、``||input(noclick):on [loud] sound||`` こんてなの **いちばんうえ** にはめよう。  
■ ``||logic:Logic||`` かてごりから ``||logic:not <>||`` えんざんをみつけて、``||variables(noclick):set [lightsOn] to [0]||`` の **``[0]`` といれかえよう**。  
■ ``||variables:Variables||`` から ``||variables:lightsOn||`` をとって、``||logic(noclick):not <>||`` えんざんの **そらのぶぶん** にはめよう。

```blocks
let lightsOn = false
input.onSound(DetectedSound.Loud, function () {
    // @highlight
    lightsOn = !(lightsOn)
    if (lightsOn) {
    	basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
    } else {
    	basic.clearScreen()
    }
})
```

## {しみゅれーたで てすと}

■ しみゅれーたをみてみよう！  
■ まいくのあいこんのしたにあるぴんくのすらいだーばーをくりっくして、じょうげにどらっぐしよう。  
💡 いまは、@boardname@ は128よりおおきいおとはぜんぶおおきいおとだとおもっているよ。おとが128をこえるたびに、らいとがついたりきえたりするはずだよ。

## {おおきいおとの しきいあたいを せっていする}

@boardname@ が、してほしくないときにおとをかんじとってしまうかもしれない。[__*おとのしきいあたい*__](#soundThreshold "いべんとをおこすために、どれくらいおおきなおとがひつようかをあらわすかず。0 = しずか、255 = さいだいのおと") をせっていするとたすけになるよ 🔉🔊

■ ``||input:Input||`` かてごりをくりっくしよう。そのしたに ``||input:...more||`` というあたらしいかてごりがあらわれるはずだよ。  
■ ``||input:...more||`` から ``||input:set [loud] sound threshold to [128]||`` をとって、からっぽの ``||basic(noclick):on start||`` こんてなのなかにはめよう。  
💡 おとのしきいあたいのあたいをかえてみて、てをたたくたびに、らいとがきえていたらつき、ついていたらきえるようにしてみよう。

```blocks
// @highlight
input.setSoundThreshold(SoundThreshold.Loud, 128)
```

## {てすと、だい2かい}

しみゅれーたでこーどをてすとするのをわすれないでね！

あたらしい @boardname@（うえに **ぴかぴかのきんのろご** があるもの）をもっていたら、このこーどをだうんろーどしてためしてみよう！

```blocks
let lightsOn = false
input.onSound(DetectedSound.Loud, function () {
    lightsOn = !(lightsOn)
    if (lightsOn) {
    	basic.showLeds(`
            # # # # #
            # . . . #
            # . . . #
            # . . . #
            # # # # #
            `)
    } else {
    	basic.clearScreen()
    }
})
input.setSoundThreshold(SoundThreshold.Loud, 128)
```

```validation.global
# BlocksExistValidator
```

```template
//
```