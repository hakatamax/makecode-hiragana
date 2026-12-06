# じゅんびと てじゅん

## micro:bitの じゅんびと こーでぃんぐの かんがえ

このぶんしょは、かがくじっけんのためにでーたをあつめてきろくするのに micro:bit をつかうことなるほうほうをせつめいする。じっけんからでーたをあつめるほうほうはいくつかある。いちばんかんたんなのは、でーたを LED がめんにひょうじさせて、でーたをかみにてできろくすることである。でーたは MakeCode をつかってあつめることもできる。3ばんめのほうほうは、2つの micro:bit をつかって、1つがでーたをかんさつし、それからけっかを2ばんめにむせんでおくることで、えんかくででーたをあつめることができる。

### ~ hint

#### でーた しゅうしゅう がいよう びでお

@boardname@ からでーたがどのようにあつめられ、みられ、ぶんせきされるかを、このびでおでみよう。

https://youtu.be/tZy9Ev21B4c

### ~

## でーた しゅうしゅうの せんたくし

### せんたくし 1 - LED ひょうじ

でーたしゅうしゅうは、``||basic:Basic||`` つーるぼっくすの ``|||basic:show number||`` ぶろっくをつかって、ことなる micro:bit せんさーからあつめたでーたを LED にひょうじするようじゅんびできる:

```blocks
basic.showNumber(input.temperature())
```

でーたがひょうじされると、それをさらなるぶんせきのためにかみにきろくできる。

でーたは、``||led:LED||`` つーるぼっくすの ``||led:plot bar graph||`` ぶろっくをつかって、micro:bit にぐらふでひょうじすることもできる。 
    
```blocks
led.plotBarGraph(
    input.temperature(), 0
    )
```
### せんたくし 2 - MakeCodeと USB せつぞく

MakeCode をつかうと、USB けーぶるでつながっているとき、micro:bit からでーたをちょくせつよむことができる。でーたは、WebUSB をこえたしりあるでーたせつぞくをつかって、micro:bit からぶらうざーにおくることができる。しりあるせつぞくであつめたでーたはぐらふかでき、でーたをだうんろーどできる。このふぁいるは、さらなるぶんせきのためにひょうけいさんそふとでひらくことができる。このでーたきろくぎじゅつをつかって、おおくのことなるしゅるいのじっけんをおこなうことができる。

MakeCode から micro:bit にだうんろーどされたぷろぐらむと、つながったままの USB けーぶるで、
``||led:plot bar graph||`` はじどうてきにでーたを MakeCode にあっぷろーどする。

```blocks
led.plotBarGraph(
    input.temperature(), 0
    )
```

かわりに、**こうど** つーるふしにある ``||serial:serial||`` つーるぼっくすの ``||serial:serial write value||`` ぶろっくをつかうこともできる。これは、おんどとひかりのようなことなるあたいをおくるひつようがあるばあいにやくたつ。

```blocks
serial.writeValue("Celsius", input.temperature())
```

ぷろぐらむがうごいているとき、むらさきの **でーたをでばいすにひょうじ** ぼたんがしみゅれーたーのしたにあらわれる。ぼたんをくりっくすると、かんさつされているでーたを、**でーたをでばいすにひょうじ** うぃんどうでかんさつし、ぐらふかできる。

![でーたを みせる でばいす ぼたん](/static/courses/ucp-science/data-collection/show-data-device.jpg)

ぐらふはあおいはこできょうちょうされている。あかくきょうちょうされたはこのなかの **だうんろーど** ぼたんは、きろくされたでーたを CSV ふぁいるとしてだうんろーどでき、それはひょうけいさんそふとでひらいてぶんせきできる。

![きろくされた おんどの あたいの ぐらふ](/static/courses/ucp-science/data-collection/temperature-graph.jpg)

### せんたくし 3 - むせんで あつめて、うけとる むせんに ひょうじ

むせんこまんどをつかって、でーたをあつめてきろくするために、2つの micro:bit をつかうことができる。1つの micro:bit はえんかくでじゅんびでき、もう1つの micro:bit はでーたをかんさつするのにつかえる。さいしょの micro:bit は、かんさつしたでーたを、かんさつしゃがきろくするために2ばんめの micro:bit におくることができる。2つの micro:bit がむせんでつうしんできるようじゅんびするには、それらはおなじむせんぐるーぷにいるひつようがある。

#### micro:bit むせん そうしん こーど

こーどのはじまりでは、たいとるがひょうじされ、むせんぐるーぷ 99 がじゅんびされ、さいしょの ``temperature`` へんすうが `0` にせっていされる。

forever るーぷでは、おんどは micro:bit せんさーからあつめられ、``temperature`` へんすうにほぞんされる。おんどは LED ひょうじにひょうじされる。ぐるーぷ `99` のすべての micro:bit むせんにむせんしんごうがおくられる。ぷろぐらむは1000みりびょういちじていしし、それからふたたびるーぷする。

```blocks
let temperature = 0
basic.showString("TEMPERATURE REMOTE")
radio.setGroup(99)
basic.forever(() => {
    temperature = input.temperature()
    basic.showNumber(temperature)
    radio.sendNumber(temperature)
    basic.pause(1000)
})
```

#### むせん うけとり こーど

こーどのはじまりでは、たいとるがひょうじされ、むせんぐるーぷ 99 がじゅんびされ、さいしょの ``temperature`` へんすうが `0` にせっていされる。

むせんじゅしんいべんとでは、おんどはおくる micro:bit のむせんからうけとられる。うけとったおんどは、そののち LED ひょうじにひょうじされる。これは、むせんしんごうがうけとられるたびにくりかえされる。

```blocks
let temperature = 0
radio.setGroup(99)
basic.showString("TEMPERATURE RECEIVER")
radio.onReceivedNumber(function (receivedNumber) {
    basic.showNumber(receivedNumber)
})
```

### しりある しゅつりょくつき むせん うけとり こーど

このこーどはあがとおなじだが、たんご `"Celsius"` とおんどを、USB しりあるせつぞくで MakeCode にかきこむついかのこーどぎょうが1ぎょうくわえられている。これは、[せんたくし 2](#option-2-makecode-and-a-usb-connection) でまえにせつめいされたとうりである。


```blocks
let temperature = 0
basic.showString("TEMPERATURE RECEIVER SERIAL")
radio.setGroup(99)
radio.onReceivedNumber(function (receivedNumber) {
    basic.showNumber(receivedNumber)
    serial.writeValue("Celsius", receivedNumber)
})
```

## かそくど でーたを あつめる さむぷる ぷろじぇくと

このさんぷるぷろじぇくとは、micro:bit のかそくどせんさーからでーたをあつめるための2つの micro:bit のこーでぃんぐをしめす。また、でーたしゅうしゅうと、さらなるぶんせきのためにひょうけいさんそふとでだうんろーどされたでーたもしめす。

### 「おくりがわ」 micro:bit こーど

MakeCode for micro:bit をつかって、さいしょの micro:bit をこーどしよう。ぷろじぇくとに "Gravity Sender" となまえをつけよう。
``||basic:on start||`` いべんとは、micro:bit のたいとるときのうをすべておおもじでひょうじします。`"GRAVITY SENDER"`。

``||radio:radio set group||`` をつかってむせんぐるーぷをせっていしよう。りょうほうの micro:bit におなじむせんぐるーぷがひつようです。

```blocks
basic.showString("GRAVITY SENDER")
radio.setGroup(99)
```

``||basic:forever||`` いべんとは、かそくどの _つよさ_ をつねにかんさつし、おなじむせんぐるーぷでむせんしんごうをうけとっているかもしれないほかの micro:bit にあたいをおくります。
``||input:acceleration||`` ぶろっくのぷるだうんめにゅーをひらいて、``x`` のあたいを ``strength`` のあたいにかえよう。これにより、かそくどの x、y、z のじげんが1つのあたいにさいだいかされます。

```blocks
basic.showString("GRAVITY SENDER")
radio.setGroup(99)
basic.forever(() => {
    radio.sendNumber(input.acceleration(Dimension.Strength))
})
```

### 「うけとりがわ」 micro:bit こーど

MakeCode をつかって、2ばんめの micro:bit をじゅんびしてこーどしよう。この micro:bit は、USB けーぶるで MakeCode をとうしてこんぴゅーたーにつながったままになり、うけとっているでーたをかんさつします。

ぷろじぇくとに "Gravity Receiver" となまえをつけよう。``||basic:on start||`` いべんとは、micro:bit のたいとるときのうをすべておおもじでひょうじします。`"GRAVITY RECEIVER"`。まえとおなじように、``||basic:on start||`` いべんとにこめんとをくわえよう: ぷろじぇくとのなまえ、さくしゃ、さくせいび。``||radio:radio set group||`` ぶろっくをつかってむせんぐるーぷをせっていしよう。りょうほうの micro:bit におなじむせんぐるーぷがひつようです。

```blocks
basic.showString("GRAVITY RECEIVER")
radio.setGroup(99)
```

``||radio:on received number||`` いべんとは、むせんぐるーぷからのむせんしんごうをつねにかんさつします。
ぐるーぷからあたいをうけとると、それは ``gravity`` へんすうにほぞんされます。
``||serial:serial write value||`` は、USB けーぶるをこえて MakeCode に2つのでーたをおくりかえします。さいしょにらべる `"gravity"` をおくり、それからさいしょの micro:bit の ``||input:acceleration||`` ほうほうからじゅうりょくとしてうけとったあたいをおくります。

```blocks
basic.showString("GRAVITY RECEIVER")
radio.setGroup(99)
radio.onReceivedNumber(function (receivedNumber) {
    serial.writeValue("gravity", receivedNumber)
})
```

### でーたの かんし、だうんろーど、ぶんせき

MakeCode から micro:bit にだうんろーどされた micro:bit のこーどと、つながった USB けーぶるで、さいしょの micro:bit からでーたをうけとりはじめる。MakeCode のしみゅれーたーのしたに、むらさきのりんかくのぼたん **でーたをでばいすにひょうじ** があらわれる。

![でーたを みせる でばいす ぼたん](/static/courses/ucp-science/data-collection/show-data-device.jpg)

**でーたをでばいすにひょうじ** ぼたんをくりっくすると、みぎにうぃんどうがひらき、うけとっているじゅうりょくでーたのあたいとぐらふがひょうじされます (ぐらふのおちこみは、micro:bit をくうちゅうに3かいなげたものです)。

![かそくどの あたいの ぐらふ](/static/courses/ucp-science/data-collection/acceleration-graph.jpg)

**だうんろーど** ぼたんは、きろくされたでーたのさいごのやく20びょうを CSV ふぁいるとしてだうんろーどできます。

![だうんろーど ぼたんつきの ぐらふ](/static/courses/ucp-science/data-collection/temperature-graph.jpg)

きろくされたでーたが CSV ひょうけいさんふぁいるとしてだうんろーどされると、それは ``"data.csv"`` となづけられる。

### ~hint

#### CSVは どこ?

CSV ふぁいるはふつう、ちょくせつひょうけいさんそふとでひらくが、ときどきひらかず、みつけるのがむずかしくなる。``C:\`` どらいぶのけんさくがひつようかもしれない。

### ~

## ~button /courses/ucp-science/data-collection/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Microbit Data Collection Methods](https://drive.google.com/open?id=13Mi6caoelyzgch6tUj-wlw0bmgS7ikGEwYR2a37mEww)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)


```package
radio
```