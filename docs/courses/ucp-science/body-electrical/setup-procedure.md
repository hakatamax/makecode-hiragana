# じゅんびと てじゅん

## じゅんび

1. じっけんをけいかくし、せっけいする。
2. ぴん **0** とせっちぴん (**GND**) のせつぞくで、わいやーを micro:bit につなぐ。ぴん **0** は、それとせっちのかんをながれるでんりゅうをけんしゅつする。じんたいは、しんけいけいからきんにくへつねにでんりゅうをおくりだしている。
3. どうせんのむいたはじをまいて、がかようてーぷでからだのことなるばしょのひふにはる。
4. でーたしゅうしゅうのぶんしょをけいかくし、せっけいする。
5. @boardname@ をぷろぐらむする。
6. ことなるでーたしゅうしゅうのばめんでじっけんする (このじっけんでは、からだのいくつかのことなるばしょをためすことができる。また、すわっているときや、うごきやうんどうのさいちゅうにからだをかんさつして、ちがいがあるかみることもできる)。
7. じっけんのはっけんとかんさつをほうこくする。

![からだの わいやーに つながった micro:bit](/static/courses/ucp-science/body-electrical/body-wires-connect.jpg)

## こーどと でーた しゅうしゅう

このぷろじぇくとは、[でーたしゅうしゅう](/courses/ucp-science/data-collection/setup-procedure) れっすんでせつめいされたように、MakeCode をつかってでーたをあつめてきろくするために、2つの micro:bit をつかう。

## せんたくし 2 — MakeCodeと USB せつぞく

MakeCode をつかうと、USB けーぶるでつながっているとき、micro:bit からでーたをちょくせつよむことができる。でーたは、WebUSB をこえたしりあるでーたせつぞくをつかって、micro:bit からぶらうざーにおくることができる。しりあるせつぞくであつめたでーたはぐらふかでき、でーたをだうんろーどできる。さいごのやく20びょうのでーただけが ``"data.csv"`` ふぁいるとしてだうんろーどできる。これにより、りあるたいむででーたをあつめることができる。このふぁいるは、さらなるぶんせきのためにひょうけいさんそふとでひらくことができる。このでーたきろくぎじゅつをつかって、おおくのことなるしゅるいのじっけんをおこなうことができる。 

### さいしょだけ いべんと

1. MakeCode for @boardname@ をつかって、さいしょの @boardname@ をこーどしよう。
2. ぷろじぇくとに "Body Electricity Sender" となまえをつけよう。
3. ``||basic:on start||`` いべんとは、@boardname@ のたいとるときのうをすべておおもじでひょうじします。``"BODY ELECTRICAL"``。
4. へんすう ``ekg`` または ``bodyElectricity`` をせっていして、そのかいしちを `0` にしょきかしよう。

### ずっと いべんと

1. ``ekg`` または ``bodyElectricity`` へんすうを、「analog read pin (0)」からあたいをしゅとくするようせっていする。これは、からだにはられた2ほんのわいやーと micro:bit のかんをからだをとうしておくられるでんりゅうをけんしゅつする。これは、0 - 1024 のまのでじたるかずにへんかんされるあなろぐよみとりである。
2. つぎのぎょう、``||basic:serial write value||`` (``"EKG"`` と ``ekg`` へんすうにほぞんされたあたい) をつかって、USB せつぞくをこえてこんぴゅーたーと @boardname@ へあたいを MakeCode におくりかえす。

```blocks 
// Body Electricity
let ekg = 0
basic.showString("EKG")

// forever loop reading data on pin(0)
basic.forever(() => {
    ekg = pins.analogReadPin(AnalogPin.P0)
    serial.writeValue("EKG", ekg)
})
```

### ぶんせきする

ぐらふかされたでーたのいちぶさんぷるがこれです:

![でーた びゅーに ぐらふされた でーたの さむぷる](/static/courses/ucp-science/body-electrical/sample-graph.jpg)

むらさきの **だうんろーど** ぼたんをつかって、あつめてかんさつしたでーたをだうんろーどしよう。
``"data.csv"`` ふぁいるのおなじでーたは、ひょうけいさんそふとではこのようにみえるかもしれない:

![すぷれっどしーとの EKG でーたの すがた](/static/courses/ucp-science/body-electrical/spreadsheet-view.jpg)

もうすこしそくていをしよう:

1. ひょうけいさんそふとで、ことなるほうほうででーたをぐらふにしてみよう。
2. からだのべつのばしょのでーたをあつめてみよう。

## せんたくし 3 — むせんで あつめて、うけとる むせんに ひょうじ

むせんこまんどをつかって、でーたをあつめてきろくするために、2つの @boardname@ をつかうことができる。1つの @boardname@ はえんかくでじゅんびでき、もう1つの @boardname@ はでーたをかんさつするのにつかえる。さいしょの @boardname@ は、かんさつしたでーたを、かんさつしゃがきろくするために2ばんめの @boardname@ におくることができる。むせんでつうしんできるよう2つの @boardname@ をじゅんびするには、それらはおなじむせんぐるーぷにいるひつようがある。ついかじょうほうは、[でーたしゅうしゅう](/courses/ucp-science/data-collection/setup-procedure) れっすんをみよう。

2つの @boardname@ をつかって、1つででーたをあつめて、USB けーぶるで MakeCode につながった2ばんめの @boardname@ におくることで、じっけんはえんかくででーたをあつめてきろくできる。これにより、にんがうんどうしたりうごいたりしているまに、からだのでんきでーたをあつめることができる。

### micro:bit むせん そうしん こーど

このそうしん @boardname@ は、``||basic:on start||`` いべんとをつかって、きどうしたときの @boardname@ のたいとる、むせんぐるーぷ、そしてぴん **0** からうけとったでーたをあつめてほぞんできる ``bodyElectricity`` へんすうをせっていする。

``||basic:forever||`` いべんとは、ぴん **0** のでんきをよみとり、へんすう ``bodyElectricity`` にほぞんする。それはそののち、むせんをこえてじゅしん @boardname@ におくられる。 
 
```blocks
// Body Electricity Project
basic.showString("EKG")
let bodyElectricity = 0
radio.setGroup(99)

// forever loop that collects body electricity and send it over the radio
basic.forever(() => {
    bodyElectricity = pins.analogReadPin(AnalogPin.P0)
    radio.sendNumber(bodyElectricity)
})
```

### micro:bit むせん うけとり こーど

このじゅしん @boardname@ は、「on start」いべんとをつかって、きどうしたときの @boardname@ のたいとる、むせんぐるーぷ、そしてうけとったでーたをあつめてほぞんする ``bodyElectricity`` へんすうをせっていする。

``||radio:on received number||`` いべんとは、おくる @boardname@ からおくられたかずのあたいをよみとる。そのかずは、そののち ``bodyElectricity`` へんすうにほぞんされる。ぴん **0** のでんきをよみとり、へんすう ``bodyElectricity`` にほぞんする。さいごのぎょう、しりあるかきだしこまんどをつかって、てきすと `"Body Electricity"` らべると ``bodyElectricity`` へんすうのあたいを MakeCode におくりかえす。でーたは、1びょうに10から20かいさんぷるされておくられる。
 
```blocks
// Body Electricity Receiver
basic.showString("BODY ELEC")
let bodyElectricity = 0
radio.setGroup(99)

// Radio Receiver event
radio.onReceivedNumber(function (receivedNumber) {
    bodyElectricity = receivedNumber
    serial.writeValue("Body Electricity", bodyElectricity)
})
```

## しつもん

1. しんぱくすうとのかんけいをかんさつできるか? こきゅうとは? 
2. したにかぎられたきんにくしかないきんにくとひふにつないだときとちがいはあるか?
3. しんごうのつよさがよりつよくなるのはいつか?
4. あなろぐよみとりとでじたるしゅつりょくのかんけいはなにか?
5. ひょうけいさんそふとで、すうびょうとすうびょうかんをぐらふにすると、おこっていることのことなるえがえられるか?

## はってん

### うんどうの かんし

だれかがうんどうしているまにでーたをあつめるじっけんをじゅんびしよう。 

### ほかの かせつと じっけんを かんがえる

EKG やほかのからだのでんきしんごうについてしらべよう。

# ~button /courses/ucp-science/body-electrical/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Body Electrical & Waves](https://drive.google.com/open?id=1KofuOt0v1lmQhQyJux1XWDVoCDeslcjDFysjStFmo1w)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

```package
radio
```