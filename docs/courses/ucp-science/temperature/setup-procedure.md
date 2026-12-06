# じゅんびと てじゅん

## じゅんび

* じっけんをけいかくし、せっけいする

>でーたはどのようなかんきょうであつめられるか? @boardname@ はじっぷろっくふくろでほごするひつようがあるか? じっけんのもくてきはなにか?

* でーたしゅうしゅうのぶんしょをけいかくし、せっけいする

>@boardname@ をぷろぐらむする。ことなるでーたしゅうしゅうのばめんでじっけんする。 

### ~ hint

#### ちょくしゃにっこうと かげの じっけん

おんどせんさーをつかって、にちよけがくるまをすずしくたもつにどのようなえいきょうがあるかを
みるじっけんについてのびでおをみよう。

https://youtu.be/pHDYsy6xyE4

### ~

## こーど

このぷろじぇくとは、1つの @boardname@ からはじめて、@boardname@ のおんどせんさーをつかって、げんざいのおんどをせっしであつめて @boardname@ の LED ひょうじにひょうじするようぷろぐらむする。あつめたでーたは、えんぴつでかみにてできろくできる。

### MakeCode ぷろぐらみんぐ かんきょう

1. ぶらうざーで MakeCode えでぃたーをひらこう: @homeurl@。
2. または、[Windows 10 MakeCode](https://www.microsoft.com/store/apps/9PJC7SV48LCX) あぷりをだうんろーどしてつかおう。

### おんど ぷろじぇくと 1 - LED ひょうじ

#### さいしょだけ いべんと

1. ぷろじぇくとに "Temperature Collection" となまえをつけよう。
2. ``||basic:on start||`` いべんとは、@boardname@ のたいとるともくてきをすべておおもじでひょうじします。`"TEMPERATURE"`。てきすとは ``||basic:show string||`` ぶろっくにいれられます (たいとるは ``||basic:on start||`` いべんとにいれられるので、@boardname@ がきどうしたときに、それがなにをするようぷろぐらむされているかがひょうじされます。LED ひょうじでひょうじされるときによみやすいため、すべておおもじでかかれています)。

```blocks
basic.showString("TEMPERATURE COLLECTION")
```

#### ずっと いべんと

``||basic:forever||`` いべんとでは、@boardname@ のおんどせんさーからおんどでーたをけいぞくてきにあつめることができる。でーたは、``||basic:Basic||`` つーるぼっくすの ``||basic:show number||`` ぶろっくをつかって、LED のひょうじにおくることができる。

```blocks
basic.forever(() => {
    basic.showNumber(input.temperature())
});
```

でーたがひょうじされると、それをさらなるぶんせきのためにかみにきろくできる。

でーたは、``||led:LED||`` つーるぼっくすの ``||led:plot bar graph of||`` ぶろっくをつかって、ぐらふでひょうじすることもできる。 

```blocks
basic.forever(() => {
    led.plotBarGraph(
        input.temperature(), 0
        )
});
```

**ばりえーしょん:** ``||basic:forever||`` るーぷをつかうかわりに、**A** と **B** のぼたんを、せっしかかしでおんどをひょうじするようぷろぐらむすることもできます。

### おんど ぷろじぇくと 2 - MakeCodeと USB せつぞく

MakeCode をつかうと、でーたきろくやほかのたのしいじっけんのために、@boardname@ からしりあるでーたをちょくせつよむことができる。これにより、りあるたいむででーたをあつめることができ、ひょうけいさんそふとでのついかぶんせきのために CSV ふぁいるでだうんろーどできる。

MakeCode から @boardname@ にだうんろーどされたぷろぐらむと、つながったままの USB けーぶるで、**こうど** つーるふしにある ``|serial:Serial||`` つーるぼっくすの ``||serial:serial write value||`` ぶろっくをつかう。

```blocks
basic.forever(() => {
	serial.writeValue("Celsius", input.temperature())
});
```

ぷろぐらむがうごいているとき、むらさきの **でーたをでばいすにひょうじ** ぼたんがしみゅれーたーのしたにあらわれる。ぼたんをくりっくすると、かんさつされているでーたを **でーたをでばいすにひょうじ** うぃんどうでかんさつし、ぐらふかできる。 

![でばいすを みせる ぼたん](/static/courses/ucp-science/temperature/show-device.png)

ぐらふはあおいはこできょうちょうされている。あかくきょうちょうされたはこのなかの **だうんろーど** ぼたんは、きろくされたでーたを CSV ふぁいるとしてだうんろーどでき、それはひょうけいさんそふとでひらいてぶんせきできる。

![でーたを えくすぽーと](/static/courses/ucp-science/temperature/export.png)
 
### おんど ぷろじぇくと 3 - むせんで あつめて、うけとる むせんに ひょうじ

むせんこまんどをつかって、でーたをあつめてきろくするために、2つの @boardname@ をつかうことができる。1つの @boardname@ はえんかくでじゅんびでき、もう1つの @boardname@ はでーたをかんさつするのにつかえる。さいしょの @boardname@ は、かんさつしたでーたを、かんさつしゃがきろくするために2ばんめの @boardname@ におくることができる。2つの @boardname@ がむせんでつうしんできるようじゅんびするには、それらはおなじむせんぐるーぷにいるひつようがある。

#### むせん そうしん こーど

こーどのはじまりでは、たいとるがひょうじされ、むせんぐるーぷ `99` がじゅんびされ、さいしょの ``temperature`` へんすうが `0` にせっていされる。

``||basic:forever||`` るーぷでは、おんどは @boardname@ せんさーからあつめられ、``temperature`` へんすうにほぞんされる。おんどは LED ひょうじにひょうじされる。ぐるーぷ 99 のすべての @boardname@ むせんにむせんしんごうがおくられる。ぷろぐらむは `1000` みりびょういちじていしし、それからふたたびるーぷする。

```blocks
let temperature = 0
basic.showString("TEMPERATURE RADIO REMOTE")
radio.setGroup(99)
basic.forever(() => {
    temperature = input.temperature()
    basic.showNumber(temperature)
    radio.sendNumber(temperature)
    basic.pause(1000)
})
```

#### むせん うけとり こーど

こーどのはじまりでは、たいとるがひょうじされ、むせんぐるーぷ `99` がじゅんびされ、さいしょの ``temperature`` へんすうが `0` にせっていされる。

``||radio:on received number||`` いべんとでは、おんどはおくる @boardname@ のむせんからうけとられる。うけとったおんどは、そののち LED ひょうじにひょうじされる。これは、むせんしんごうがうけとられるたびにくりかえされる。

```blocks
let temperature = 0
basic.showString("TEMPERATURE RADIO RECEIVER")
radio.setGroup(99)
radio.onReceivedNumber( function(receivedNumber) {
    basic.showNumber(receivedNumber)
})
```

#### しりある しゅつりょくつき むせん うけとり こーど

このこーどはあがとおなじだが、「Celsius」というたんごとおんどを、USB しりあるせつぞくで MakeCode あぷりにかきこむついかのこーどぎょうが1ぎょうくわえられている。これは、うえの **ぷろじぇくと 2** のふしでせつめいされたのとおなじである。

```blocks
let temperature = 0
basic.showString("TEMPERATURE RADIO RECEIVER SERIAL")
radio.setGroup(99)
radio.onReceivedNumber( function(receivedNumber) {
    basic.showNumber(receivedNumber)
    serial.writeValue("Celsius", receivedNumber)
})
```

## はってん

### かしへの へんかん

おんどのあたいをかしでかえすようこーどをしゅうせいしよう。しき: ``C = (F - 32) / (9/5)``。

### おくがいの てんき すてーしょん

むせんせつぞくをつかって、そとのおんどをあつめてきろくしよう。

### れいぞうこと れいとうこの おんど もにたー

むせんせつぞくをつかって、そとのおんどをあつめてきろくしよう。1ふんに1かい、または1じかんにすうかいだけおんどをけんしゅつしてほうこくするようじゅんびすることもできる。おんどがあるれべるよりあがったら、けいほうをならす (おんがくのおとをさいせいする) ようじゅんびすることもできる。

### ちがう たかさでの おんど

すうにんのせいとが micro:bit をつかって、すんでいるばしょのことなるひょうこうのおんどをきまったじこくにかんさつし、ことなるひょうこうやちいきのおんどにぱたーんがあるかみることができる。

## ~button /courses/ucp-science/temperature/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Temperature Data](https://drive.google.com/open?id=1X6FeANka2qcMC2ZFQgSSxEoHxsQc--6a0Pk9xxMOwE8)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

```package
radio
```