# ふきとばせ

## {はじめに その1 @unplugged}

👻 たいへん！ @boardname@ にへいぶんというなまえのおばけがとりついているよ 👻

このちゅーとりあるでは、へいぶんをふきとばすほうほうをまなぼう 🌬️

![Blow away banner message](/static/mb/projects/blow-away.png)

## {おばけの じゅんび}

やせいのへいぶんがあらわれた！

■ ``||basic:Basic||`` かてごりから ``||basic:show icon [ ]||`` をみつけて、``||basic:on start||`` こんてなについかしよう。  
■ はーとのあいこんをくりっくして、おばけをひょうじするようにせっていしよう。  
💡 ``show icon`` のどろっぷだうんめにゅーのせんたくしにかーそるをあわせると、それぞれのでざいんのなまえがみられるよ。

```blocks
// @highlight
basic.showIcon(IconNames.Ghost)
```

---

## {るーぷの じゅんび}

■ ``||loops:Loops||`` かてごりから ``||loops:repeat [4] times||`` るーぷをみつけて、からっぽの ``||basic(noclick):forever||`` こんてなのなかにはめよう。   
💡 ``forever`` こんてながもうあるのに、なぜ [__*くりかえしるーぷ*__](#repeatLoop "きめられたかいすうだけこーどをくりかえす") がひつようなのかな？ ``forever`` には、さけたいまちじかんがくみこまれているからだよ！

```blocks
basic.forever(function () {
    // @highlight
    for (let index = 0; index < 4; index++) {
            
    }
})
```

## {じょうけんの じゅんび}

へいぶんはさわがしいのがきらいで、おとがおおきすぎるとふきとんでしまうよ。[__*もしぶん*__](#ifstatement "このじょうけんがあえば、なにかをする") をつかっておとをちぇっくしよう。

■ ``||logic:Logic||`` から ``||logic:if <true> then||`` ぶんをとって、からっぽの ``||loops(noclick):repeat [4] times do||`` るーぷのなかにはめよう。  
■ ``||logic:Logic||`` にもどって ``||logic:<[0] [=] [0]>||`` のくらべるぶろっくをとろう。  
■ ``||logic:<[0] [=] [0]>||`` をはめて、``||logic(noclick):if then||`` ぶんの ``||logic(noclick):<true>||`` のじょうけんと **いれかえよう**。

```blocks
basic.forever(function () {
    // @highlight
    for (let index = 0; index < 4; index++) {
        // @highlight
        if (0 == 0) {
            
        }   
    }
})
```

## {ふきとばす おと}

[__*おとのしきいあたい*__](#soundThreshold "いべんとをおこすために、どれくらいおおきなおとがひつようかをあらわすかず。0 = しずか、255 = さいだいのおと") をへいぶんのみみのかわりにつかおう。

■ ``||input:Input||`` かてごりから ``||input:sound level||`` をどらっぐして、``||logic(noclick):<[0] [=] [0]>||`` のくらべるぶろっくの **ひだりの** ``0`` と **いれかえよう**。  
■ ``||logic(noclick):[sound level] [=] [0]||`` の **しんんなか** のどろっぷだうんをつかって、くらべほうを **``>``**（よりおおきい）にかえよう。  
■ さいごに、くらべるぶろっくの **みぎがわ** が ``128`` になるようにして、ぜんたいが **``sound level > 128``** とよめるようにしよう。  
💡 これは、へいぶんが ``128`` よりおおきいおとならなんでもきこえるということだよ。

```blocks
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        // @highlight
        if (input.soundLevel() > 128) {
            
        }   
    }
})
```

## {へんすうを つくる}

へいぶんのうごきをおぼえておくために [__*へんすう*__](#variable "かわるかもしれないじょうほうをいれておくもの") をつくろう。

■  ``||variables:Variables||`` かてごりで ``へんすうをついかする...`` をくりっくして、``col`` というなまえのへんすうをつくろう。  
💡 ``col`` は "column"（れつ）のみじかいかたちだよ。  
■  **もう1つ** へんすうをつくって、``row`` というなまえをつけよう。

## {LEDを ずらす その1}

へいぶんがふきとんでいるのをみせるために、らんだむならいとのあつまりをよこにうごかしたいよね。

■ ``||variables:Variables||`` かてごりに ``||variables:set [row] to [0]||`` というせんたくしがあるはずだよ。そのぶろっくをからっぽの ``||logic(noclick):if then||`` ぶんのなかにどらっぐしよう。  
■ ``||math:Math||`` かてごりから ``||math:pick random [0] to [10]||`` をみつけてはめて、``||variables(noclick):set [row] to [0]||`` ぶろっくの ``[0]`` と **いれかえよう**。  
■ さいだいのかずを ``10`` から **``4``** にかえよう。  
💡 らんだむなあたいのさいだいを4にしているのは、@boardname@ のらいとのれつとぎょうが0、1、2、3、4とばんごうがついているからだよ。

```blocks
let row = 0
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        if (input.soundLevel() > 128) {
            // @highlight
            row = randint(0, 4)    
        }   
    }
})
```

## {LEDを ずらす その2}

■ ``||variables:Variables||`` にもどって、もう1つ ``||variables:set [row] to [0]||`` をひきだそう。これを `if then` ぶんのさいご（**いちばんした**）におこう。  
■ **どろっぷだうんめにゅー** をつかって、あたらしいぶろっくが ``||variables(noclick):set [col] to [0]||`` とよめるようにせっていしよう。  
■ ``||math:Math||`` かてごりから、もう1つ ``||math:pick random [0] to [10]||`` をとってはめて、``||variables(noclick):set [col] to [0]||`` ぶろっくの ``[0]`` と **いれかえよう**。  
■ さいだいのかずを ``10`` から **``4``** にかえよう。  

```blocks
let col = 0
let row = 0
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        if (input.soundLevel() > 128) {
            row = randint(0, 4)   
            // @highlight
            col = randint(0, 4)         
        }   
    }
})
```

## {1つの てんで じょうけんづけ}

らいとをうごかすじかんだよ！

■ ``||logic:Logic||`` から、もう1つ ``||logic:if <true> then||`` をとって、``||loops(noclick):repeat [4] times do||`` るーぷの **うちがわのいちばんした**、``||logic(noclick):if [sound level] [>] [128]||`` ぶんのすぐしたにはめよう。  
■ ``||led:Led||`` かてごりから ``||led:point x [0] y [0]||`` をみつけてどらっぐし、**あたらしい** ``||logic(noclick):if then||`` ぶんの ``||logic(noclick):<true>||`` のじょうけんと **いれかえよう**。  
💡 このぶろっくは、きめられた ``x`` と ``y`` のざひょうのてんでらいとがついているかをてすとするよ。

```blocks
let col = 0
let row = 0
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        if (input.soundLevel() > 128) {
            row = randint(0, 4)
            col = randint(0, 4)         
        }
        // @highlight
        if (led.point(0, 0)) { }
    }
})
```

## {LEDを けして つけなおす}

へいぶんがふきとぶあにめーしょんのこうかをつくるために、ついているらいとをけして（``unplot``）、ちがうばしょでもういちどつけよう（``plot``）。

■ ``||led:Led||`` から ``||led:unplot x [0] y [0]||`` をとって、からっぽの ``||logic(noclick):if <point x [0] y [0]> then||`` ぶんのなかにはめよう。  
■ ``||led:Led||`` にもどって ``||led:plot x [0] y [0]||`` をとろう。いまついかした ``||led(noclick):unplot x [0] y [0]||`` ぶろっくの **した** にはめよう。

```blocks
let col = 0
let row = 0
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        if (input.soundLevel() > 128) {
            row = randint(0, 4)
            col = randint(0, 4)         
        }
        // @highlight
        if (led.point(0, 0)) {
            led.unplot(0, 0)
            led.plot(0, 0)
        }
    }
})
```

## へんすうを せっていする

``||led:Led||`` かてごりのぶろっくが **3つ** あることにきづいてね。3つとも ``||led(noclick):x||`` ``[0]`` と ``||led(noclick):y||`` ``[0]`` のざひょうをもっているよ。この **2つ** のすてっぷでは、ぜんぶの ``||led(noclick):x||`` のうしろに ``||variables:col||`` へんすうが、ぜんぶの ``||led(noclick):y||`` のうしろに ``||variables(noclick):row||`` へんすうがくるようにせっていしよう。  
■ ``||variables:Variables||`` から ``||variables:col||`` を3つとって、つぎの3つのぶろっくの **``x`` のあたいといれかえよう**：  
**1.** ``||led(noclick):point x [0] y [0]||``  
**2.** ``||led(noclick):unplot x [0] y [0]||``  
**3.** ``||led(noclick):plot x [0] y [0]||``  
■ ``||variables:Variables||`` にいって ``||variables:row||`` を3つとって、おなじ3つのぶろっくの **``y`` のあたいといれかえよう**。

```blocks
let col = 0
let row = 0
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        if (input.soundLevel() > 128) {
            row = randint(0, 4)
            col = randint(0, 4)         
        }
        // @highlight
        if (led.point(col, row)) {
            led.unplot(col, row)
            led.plot(col, row)
        }
    }
})
```

## {LEDを うごかす}

いまは、おなじばしょでらいとをけしてつけなおしているよね。ほんとうは、つけなおすらいとをまいかいほんのすこしみぎにうごかして、こうしのうえになにものこらなくなるまでつづけたいんだ。

■ ``||math:Math||`` から ``||math:[0] [+] [0]||`` えんざんをみつけて、``||led(noclick):plot x [col] y [row]||`` ぶろっくの ``||variables(noclick):col||`` と **いれかえよう**。  
💡 ``||basic(noclick):forever||`` こんてなぜんたいをうごかすと、わーくすぺーすにはいいろになった ``col`` へんすうがみつかるはずだよ。  
■ はいいろになった ``||variables(noclick):col||`` へんすう（またはあたらしいもの）をとって、**さいしょの ``[0]``** といれかえて、えんざんが ``||math(noclick):[col] [+] [0]||`` とよめるようにしよう。  
■ **2ばんめの ``[0]``** を **``[1]``** といれかえて、えんざんが ``||math(noclick):[col] [+] [1]||`` とよめるようにしよう。

```blocks
let col = 0
let row = 0
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        if (input.soundLevel() > 128) {
            row = randint(0, 4)
            col = randint(0, 4)         
        }
        // @highlight
        if (led.point(col, row)) {
            led.unplot(col, row)
            led.plot(col + 1, row)
        }
    }
})
```

## {しみゅれーたで てすと}

しみゅれーたをみてみよう！

■ まいくのあいこんのしたにあるぴんくのばーをくりっくしよう。えらんだおとのかず（わたしたちは ``128`` をつかったよ！）よりうえにどらっぐして、へいぶんをふきとばそう。  
■ あたらしい @boardname@（うえに **ぴかぴかのきんのろご** があるもの）をもっていたら、このこーどをだうんろーどしてためしてみよう！  
💡 @boardname@ のちかくでふいて、へいぶんがとんでいくのをみよう 💨  
💡 @boardname@ のりせっとぼたん（うしろにあるよ！）をつかって、へいぶんをつれもどそう 👻

```blocks
let col = 0
let row = 0
basic.showIcon(IconNames.Ghost)
basic.forever(function () {
    for (let index = 0; index < 4; index++) {
        if (input.soundLevel() > 128) {
            row = randint(0, 4)
            col = randint(0, 4)         
        }
        if (led.point(col, row)) {
            led.unplot(col, row)
            led.plot(col + 1, row)
        }
    }
})
```

```validation.global
# BlocksExistValidator
```