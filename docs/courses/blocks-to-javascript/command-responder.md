# こまんどれすぽんだー

## ~ avatar

ねっとわーくこまんどおうとうぷろぐらむをつくって、switchぶんのつかいかたをまなぼう。

## ~

## ぷろとこるを つくろう

こうかてきなねっとわーくつうしんには、そうしんしゃからりくえすとをうけとるほうほうと、そうしんしゃがりかいできるようにおうとうをおくりかえすほうほうがひつようです。これは、そうしんしゃとじゅしんしゃのりょうほうがつかうことにどういしたでーたのけいしきをつかうことでおこなわれます。いちれんのどうさと、でーたをようきゅうしておうとうをうけとるためのけいしきは、つうしん _ぷろとこる_ とよばれます。

## こまんどりくえすとを うけとろう

@boardname@ のために、そうしんしゃからのこまんどようきゅうにかんれんするでーたをおうとうするだけの、かんたんなぷろとこるをつくれます。まず、じゅしんがわの @boardname@ にげんざいのそくていおんどをへんしんするようもとめる ``"temp"`` というこまんどをつくりましょう。これをおこなうぷろぐらむを「こまんどおうとうぷろぐらむ」とよべます。

こまんどおうとうぷろぐらむのこーどは、``receivedString`` ひきすうをつかって、``||radio:on radio received||`` ぶろっくのなかにおさまります。``||radio:on radio received||`` ぶろっくをとりだして、わーくすぺーすにおこう。そのぶろっくのなかに、``||logic:if then||`` をいれよう。じょうけんを、``receivedString`` が ``"temp"`` とひとしいことをちぇっくするようせっていしよう。それから、``||logic:if then||`` のなかで、``||radio:radio send value||`` をつかって、おんどのげんざいのあたいをようきゅうしゃにおくりかえそう。あたいのなまえは、``receivedString`` のなかのこまんどとおなじです。これが、ぷろとこるのおうとうのぶぶんをけいせいします。

```block
radio.onReceivedString(function (receivedString) {
    if (receivedString == "temp") {
        radio.sendValue(receivedString, input.temperature())
    } 
})
```

そうしんしゃがもっとおおくのこまんどをあたえられるようにして、ぷろとこるをもっとべんりにできます。ひかりのれべる、こんぱすのほうい、かそくどについての3つのおうとうをついかしましょう。ようきゅうしゃがおくれるこれらのこまんどは: ``"light"``、``"heading"``、``"accel"`` です。

``||radio:radio send value||`` ぶろっくを ``||logic:if then||`` からとりだして、そのすぐうしろにおこう。あたらしいへんすうをつくって ``response`` となまえをつけよう。``||variables:Variables||`` のひきだしから ``||variables:response||`` へんすうをとりだして、``||input:temperature||`` ぶろっくがあるばしょの ``||radio:radio send value||`` にいれよう。``||variables:set response to||`` をとりだして、``||logic:if then||`` のなかにいれよう。あたいのすろっとの `0` があるばしょに ``||input:temperature||`` をおこう。これで、``"temp"`` こまんどのおうとうがりふぁくたりんぐされ、ほかのこまんどのおうとうをかんたんについかできるようになりました。

```block
let response = 0
radio.onReceivedString(function (receivedString) {
    if (receivedString == "temp") {
        response = input.temperature()
    }
    radio.sendValue(receivedString, response)
})
```

``||logic:if then||`` ぶろっくの **(+)** きごうをみつけて、4かいくりっくして、**3** つの ``||logic:else if||`` せくしょんと **1** つの ``||logic:else||`` せくしょんをつくろう。それぞれの ``||logic:else if||`` のじょうけんについて、``||logic:if then||`` からじょうけんをこぴーして、のこりの3つのこまんどのもじれつをいれよう。また、それぞれについて、``response`` にてきせつな ``||input:Input||`` のあたいをせっとしよう。さいごに、``||logic:else||`` せくしょんでは、みちのこまんどをうけとったばあいにそなえて、``response`` を `0` にせっとしよう。

```blocks
let response = 0
radio.onReceivedString(function (receivedString) {
    if (receivedString == "temp") {
        response = input.temperature()
    } else if (receivedString == "light") {
        response = input.lightLevel()
    } else if (receivedString == "heading") {
        response = input.compassHeading()
    } else if (receivedString == "accel") {
        response = input.acceleration(Dimension.Strength)
    } else {
        response = 0
    }
    radio.sendValue(receivedString, response)
})
```

## `switch` ぶん

JavaScriptには、ふくすうのあたいをちぇっくするこーどをかくための、とてもきょうりょくなほうほうがあります。これは、さきほどつくったこまんどおうとうぷろぐらむのような、ぷろとこるをつかっておくられるつうしんめっせーじをしょりするのにほんとうにべんりです。これは **switch** ぶんとよばれます。へんすうのとりうるあたいの1ついじょうのけーすをちぇっくすることでどうさします。けーすがへんすうのあたいといっちすると、そのけーすせんようのこーどをじっこうできます。switchぶんをつかうには、JavaScriptえでぃたにいくひつようがあります。

``switch`` ぶんと ``||logic:if then||`` をひかくするために、``"temp"`` こまんどのけーすだけをもういちどみてみましょう。こんどはJavaScriptえでぃたで。このこーどをぶろっくでもういちどつくろう:

```blocks
let response = 0
radio.onReceivedString(function (receivedString) {
    if (receivedString == "temp") {
        response = input.temperature()
    }
    radio.sendValue(receivedString, response)
})
```

JavaScriptにきりかえよう:

```typescript
let response = 0
radio.onReceivedString(function (receivedString) {
    if (receivedString == "temp") {
        response = input.temperature()
    }
    radio.sendValue(receivedString, response)
})
```

かんぜんな ``if`` ぶん（いぜんは ``||logic:if then||`` ぶろっくでした）については、``"temp"`` こまんどようのけーすが1つある ``switch`` ぶんにおきかえます。``if`` ぶんをつぎのような ``switch`` ぶんにへんこうしよう:

```typescript
let response = 0
radio.onReceivedString(function (receivedString) {
    switch (receivedString) {
        case "temp":
            response = input.temperature()
    }
    radio.sendValue(receivedString, response)
})
```

``receivedString`` ひきすうは、``switch`` ぶんが ``( )`` のなかで「きりかえ」をおこなうたいしょうです。これは、``receivedString`` のげんざいのあたいといっちするけーすをせんたくすることをいみします。けーすは、``switch`` の `{ }` のなかの ``case`` ぶんでつくられます。``case`` ぶんのしたには、そのけーすでじっこうしたいこーどがあります。ふくすうのけーすをもち、それぞれにことなるこーどをじっこうできます。

けーすにはふくすうぎょうのこーどをもつことができ、さいごは ``break`` ぶんでおわります。``break`` が ``case`` のさいごにないと、つぎの ``case`` のこーどもじっこうされてしまい、つぎの ``break`` までつづきます。こまんどおうとうぷろぐらむでは、すべての ``case`` に ``break`` をいれます。

``switch`` をつかったかんぜんなこまんどおうとうぷろぐらむのこーどはつぎのとおりです:

```typescript
let response = 0
radio.onReceivedString(function (receivedString) {
    switch (receivedString) {
        case "temp":
            response = input.temperature()
            break
        case "light":
            response = input.lightLevel()
            break
        case "heading":
            response = input.compassHeading()
            break
        case "accel":
            response = input.acceleration(Dimension.Strength)
            break
        default:
            response = 0
    }
    radio.sendValue(receivedString, response)
})
```

さいしょのけーすののちのすべてのけーすは、``||logic:else if||`` ぶろっくのかわりになります。また、``switch`` のさいごには ``default`` ぶんがあるのがわかります。これは、``||logic:if then else||`` ぶろっくの ``||logic:else||`` のぶぶんににています。``switch`` のどのけーすにもあわない ``receivedString`` のほかのすべてのあたいにたいおうします。``default`` のさいごに ``break`` をおくこともできますが、``switch`` ぶんのさいごのぶぶんなのでひつようありません。

## やってみよう！

つかうことのできる2つめの @boardname@ があるばあいは、すでにつくったこまんどおうとうぷろぐらむに、そうしんするこーどをついかしよう。こまんどの1つをそうしんしてみよう:

```blocks
radio.setGroup(1)
radio.sendString("temp")
```

``||logic:if then||`` と ``switch`` ぶんのりょうほうのばーじょんのぷろぐらむを、それぞれの @boardname@ にだうんろーどしてためそう。どちらのばーじょんもおなじようにうごくかかくにんしよう。

```package
radio
```