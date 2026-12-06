# ねこのおひるね

## {はじめに @unplugged}

ねこのらいちはたいようがだいすきで、いえによいひなたぼっこのばしょがあるかしりたがっているよ。ちょうせんしてみる？

![Cat Tanning banner message, an image of a cat](/static/mb/projects/cat-napping/1_lychee.png)

## {はじめに logging を false に せっていする}

まず、micro:bitがいつでーたをあつめているかわかるようにしたいよね。そのために [__*しんぎち*__](#boolean "ほんとうかうそかだけのもの") の [__*へんすう*__](#variable "かわるかもしれないじょうほうをいれておくもの") をつくって、@boardname@ がでーたをきろくしているかんをおいかけよう。きろくのへんすうはfalseにせっていしてはじめよう。

■ ``||variables:Variables||`` かてごりで ``へんすうをついかする...`` をくりっくして、``logging`` というなまえのへんすうをつくろう。  
■ ``||variables:Variables||`` かてごりから ``||variables:set [logging] to [0]||`` ぶろっくをとって、からっぽの ``||basic(noclick):on start||`` こんてなのなかにはめよう。  
■ ``||logic:Logic||`` かてごりから ``||logic:<false>||`` ひきすうをとってはめて、``||variables(noclick):set [logging] to [0]||`` ぶんの ``||variables(noclick):[0]||`` のあたいと **いれかえよう**。

```blocks
let logging = false
logging = false
```

## {Aを おして logging を きりかえる}

らいちが、@boardname@ のでーたきろくをいつはじめてやめるかをきめられるようにしよう。

■ ``||input:Input||`` かてごりから ``||input:on button [A] pressed||`` こんてなをとって、わーくすぺーすにどらっぐしよう。それから ``||variables:Variables||`` から ``||variables:set [logging] to [0]||`` ぶろっくをとって、``||input(noclick):on button [A] pressed||`` こんてなのなかにはめよう。  
■ ``||logic:Logic||`` かてごりから ``||logic:<not []>||`` ひきすうをとってはめて、``0`` ひきすうと **いれかえよう**。``||variables:Variables||`` かてごりにもどって ``||variables:logging||`` へんすうをとってはめて、``||logic(noclick):not <>||`` ぶんのからっぽの ``||logic(noclick):<>||`` と **いれかえよう**。

✋🛑 すこしとまって、らいちがつぎのしつもんにこたえるのをてつだってあげよう: _Aぼたんをおすたびに、なにがおきているのかな？_

```blocks
let logging = false
input.onButtonPressed(Button.A, function () {
    logging = !(logging)
})
```

## {めでみえる きろくの あいず}

@boardname@ がでーたをきろくしているときと、していないときがわかるとべんりだよね。このすてっぷでは、[__*もし〜なら / でなければ*__](#ifthenelse "しんぎのじょうけんがほんとうのときとちがうときで、ちがうこーどをじっこうする") のぶんをつかって、めでみえるあいずをつくっていくよ。

■ ``||logic:Logic||`` かてごりから ``||logic:if <true> then / else||`` ぶんをとって、``||input(noclick):on button [A] pressed||`` こんてなの **いちばんした** にはめよう。  
■ ``||variables:Variables||`` から ``||variables:logging||`` へんすうをとってはめて、``||logic(noclick):if then / else||`` ぶんの ``||logic(noclick):<true>||`` のじょうけんと **いれかえよう**。  

```blocks
let logging = false
input.onButtonPressed(Button.A, function () {
    logging = !(logging)
    if (logging) {
    } else {
    }
})
```

## {あいずの あいこんを せっていする}

■ @boardname@ がでーたをきろくしているときにがぞうをひょうじしよう。``||basic:Basic||`` かてごりから ``||basic:show icon [ ]||`` ぶろっくをとって、``||logic(noclick):if then / else||`` ぶんのからっぽの **うえのこんてな** にはめよう。  
■ "target"（てき）のあいこんをひょうじするようにせっていしよう（そらのたいようのようにみえるよ - したにすくろーるしてみつけよう！）。これは @boardname@ がでーたをあつめているかんずっとひょうじされるよ。  
💡 ``show icon`` のどろっぷだうんめにゅーのせんたくしにかーそるをあわせると、それぞれのでざいんのなまえがみられるよ。

```blocks
let logging = false
input.onButtonPressed(Button.A, function () {
    logging = !(logging)
    if (logging) {
        basic.showIcon(IconNames.Target)
    } else {
    }
})
```

## {おとの きろくの あいず}

こんどは、@boardname@ がでーたをきろくしていることがおとでわかるあいずをついかしよう！

■ ``||music:Music||`` かてごりから ``||music:play sound [dadadum] [in background]||`` ぶろっくをとって、``||logic(noclick):if then / else||`` ぶんの **うえのこんてな** の **いちばんした** にはめよう。  
■ ``[dadadum]`` どろっぷだうんをくりっくして ``nyan`` をえらび、さいせいのしかたを ``||music(noclick):[until done]||`` にせっていしよう。ぶろっくは ``||music(noclick):play melody [nyan] [until done]||`` とよめるようになるはずだよ。

```blocks
let logging = false
input.onButtonPressed(Button.A, function () {
    logging = !(logging)
    if (logging) {
        basic.showIcon(IconNames.Target)
        music.play(music.builtInPlayableMelody(Melodies.Nyan), music.PlaybackMode.UntilDone)
    } else {
    }
})
```

## {きろくが おふの ときの あいず}

■ @boardname@ がでーたをきろくしていないときはぼーどをけそう。``||basic:Basic||`` かてごりから ``||basic:clear screen||`` ぶろっくをとって、``||logic(noclick):if then / else||`` ぶんのからっぽの **したのこんてな** にはめよう。

```blocks
let logging = false
input.onButtonPressed(Button.A, function () {
    logging = !(logging)
    if (logging) {
        basic.showIcon(IconNames.Target)
        music.play(music.builtInPlayableMelody(Melodies.Nyan), music.PlaybackMode.UntilDone)
    } else {
        basic.clearScreen()
    }
})
```

## {でーたきろくの かんかく}

らいちのためにでーたきろくをせっていしよう！ めもりがたりなくならないようにしながら、らいちにじゅうぶんなでーたをあつめるために、1ふんごとに1つのでーたをあつめることにしよう。

■ ``||loops:Loops||`` かてごりから ``||loops:every [500] ms||`` こんてなをとって、わーくすぺーすについかしよう。  
■ ``500`` のどろっぷだうんをくりっくして ``1 minute`` をえらぼう。 <br />
💡 1ふんは60000msとおなじで、すうじはじどうてきにそれにかわるよ。

```blocks
loops.everyInterval(60000, function () {
})
```

## {logging へんすうの じゅんび}

こんどは [__*もし〜なら*__](#ifthen "しんぎのじょうけんがほんとうのときにこーどをじっこうする") のぶんをつかって、@boardname@ がでーたをきろくしているかんをおいかけよう。

■ ``||logic:Logic||`` かてごりから ``||logic:if <true> then||`` ぶんをとって、``||loops(noclick):every [600000] ms||`` こんてなのなかにはめよう。  
■ ``||variables:Variables||`` かてごりから ``||variables:logging||`` へんすうをひきだしてはめて、``||logic(noclick):if <true> then||`` ぶんの ``||logic(noclick):<true>||`` ひきすうと **いれかえよう**。

```blocks
let logging = false
loops.everyInterval(60000, function () {
    if (logging) {
    }
})
```

## {きろくの じゅんび - その1}

らいちはひなたのばしょがだいすき。きもちよくひなたぼっこしてねむれるばしょだからだね。だから、いえのなかのいろいろなばしょの **おんど** と **あかるさ** をはかるひつようがあるよ。

■ ``||datalogger:Data Logger||`` かてごりから ``||datalogger:log data [column [""] value [0]] +||`` ぶろっくをとって、``||logic(noclick):if [logging] then||`` ぶんの **なか** にはめよう。  
■ ``column`` ということばのうしろの ``""`` をくりっくして、"``temp``" とにゅうりょくしよう。  
■ ``||input:Input||`` かてごりから ``||input:temperature (°C)||`` ぱらめーたをえらんでどらっぐし、``value`` ということばのうしろの ``0`` と **いれかえよう**。

```blocks
let logging = false
loops.everyInterval(60000, function () {
    if (logging) {
        //@highlight
        datalogger.log(
            datalogger.createCV("temp", input.temperature())
        )
    }
})
```

## {きろくの じゅんび - その2}

■ いまはめた ``||input(noclick):temperature (°C)||`` にゅうりょくのみぎがわに ➕ ぼたんがあるよ。くりっくしてみよう。``||datalogger(noclick):column [""] value [0]||`` とかかれたあたらしいぎょうがみえるはずだよ。  
■ ``column`` ということばのうしろのからっぽの ``""`` をくりっくして、"``light``" とにゅうりょくしよう。  
■ ``||input:Input||`` かてごりから ``||input:light level||`` ぱらめーたをえらんでどらっぐし、``value`` ということばのうしろの ``0`` ぱらめーたと **いれかえよう**。

```blocks
let logging = false
loops.everyInterval(60000, function () {
    if (logging) {
        //@highlight
        datalogger.log(
            datalogger.createCV("temp", input.temperature()),
            datalogger.createCV("light", input.lightLevel())
        )
    }
})
```

## {でーたを きろくしよう！ @unplugged}

できたね！ @boardname@ V2（うえに **ぴかぴかのきんのろご** があるもの）をもっていたら、このこーどをだうんろーどしてためしてみよう！

■ いえのなかでひなたのばしょをみつけて、``A`` ぼたんをおしてでーたきろくをはじめよう - ひょうじにあいこんがでておとがなって、でーたをきろくしていることがわかるはずだよ。  
■ しばらくしたら（すくなくとも1じかんがおすすめ）、``A`` ぼたんをもういちどおしてでーたきろくをとめよう - ひょうじがきえて、でーたをきろくしていないことがわかるはずだよ。

## {でーたを みてみよう @unplugged}

でーたをきろくしたら、@boardname@ をのーとぱそこんやですくとっぷこんぴゅーたにつなごう。@boardname@ はMICROBITというなまえのUSBどらいぶのようにあらわれるよ。なかをみると、MY_DATAというふぁいるがあるよ：

![MY_DATA file highlighted in file folder](/static/mb/projects/cat-napping/11_mydata.png)

MY_DATAをだぶるくりっくしてうぇぶぶらうざでひらくと、でーたのおもてがみられるよ：

![Image of sample data file](/static/mb/projects/cat-napping/11_datafile.png)

## {らいちの おきにいり @unplugged}

いえにらいちのためのよいひなたぼっこのばしょはあるかな？ いえのなかのいろいろなばしょできろくしたあかるさとおんどをくらべてみよう！ いちばんひあたりがよくてあたたかいばしょが、きっとかのじょのおきにいりだよ ☀️😻

```template
//
```

```package
datalogger
```
