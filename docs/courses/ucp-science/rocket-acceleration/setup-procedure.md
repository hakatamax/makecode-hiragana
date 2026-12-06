# じゅんびと てじゅん

## じゅんび

1. じっけんをけいかくし、せっけいする。
2. でーたしゅうしゅうのほうほうに、むせんと MakeCode をつかう。 
3. でーたしゅうしゅうのぶんしょをけいかくし、せっけいする。
4. @boardname@ をぷろぐらむする。
5. ことなるでーたしゅうしゅうのばめんでじっけんする。
6. じっけんのはっけんとかんさつをほうこくする。

## こーどと でーた しゅうしゅう

このぷろじぇくとは、2つのことなるでーたしゅうしゅうのほうほうをさぐる。さいしょのほうほうは、しりあるせつぞくででーたをきろくするために、MakeCode と1つの @boardname@ をつかう。2ばんめのほうほうは、のーずこーんのなかの @boardname@ のむせんをつかって、かそくどのあたいを、でーたをあつめてきろくするためにこんぴゅーたーにつながったべつの @boardname@ におくりかえす。

### せんたくし 1: MakeCodeと USB せつぞく

MakeCode をつかうと、USB けーぶるでつながっているとき、@boardname@ からでーたをちょくせつよむことができる。でーたは、しりあるでーたせつぞくをつかって @boardname@ からぶらうざーにおくることができる。しりあるせつぞくであつめたでーたはぐらふかでき、でーたをだうんろーどできる。でーたは _data.csv_ ふぁいるとしてだうんろーどできる。これにより、りあるたいむででーたをあつめることができる。このふぁいるは、さらなるぶんせきのためにひょうけいさんそふとでひらくことができる。このでーたきろくぎじゅつをつかって、おおくのことなるしゅるいのじっけんをおこなうことができる。

### せんたくし 2: むせんで うけとりがわに おくる えんかく しゅうしゅう そうち

むせんこまんどをつかって、でーたをあつめてきろくするために、2つの @boardname@ をつかうことができる。1つの @boardname@ はえんかくでじゅんびでき、もう1つの @boardname@ はでーたをかんさつするのにつかえる。さいしょの @boardname@ は、かんさつしたでーたを、かんさつしゃがきろくするために2ばんめの @boardname@ におくることができる。むせんでつうしんできるよう2つの @boardname@ をじゅんびするには、それらはおなじむせんぐるーぷにいるひつようがある。ついかじょうほうは、[でーたしゅうしゅう](/courses/ucp-science/data-collection) れっすんをみよう。

2つの @boardname@ をつかって、1つででーたをあつめて、USB けーぶるで MakeCode につながったもう1つにおくり、じっけんがえんかくででーたをあつめてきろくできるようにしよう。これにより、はなれたばしょでかそくどでーたをあつめることができる。

## むせんを つかう ほうほうの こーでぃんぐ

### おくりがわ @boardname@ こーど

そうしん @boardname@ は、``||basic:on start||`` いべんとをつかって、きどうしたときの @boardname@ のたいとるとむせんぐるーぷをせっていする。

1. MakeCode をつかって、さいしょの @boardname@ をこーどしよう。
2. ぷろじぇくとに “Rocket Launch Sender” となまえをつけよう。
3. ``||basic:on start||`` いべんとは、@boardname@ のたいとるときのうをすべておおもじでひょうじします。“ACCEL Z”。
4. ``||basic:on start||`` いべんとにこめんとをくわえよう: ぷろじぇくとのなまえ、さくしゃ、さくせいび。
5. さぎょうするばんごう、またはちゃんねるをあたえてむせんぐるーぷをせっていしよう (このれいではぐるーぷ `10` をつかいます)。

```blocks
// Rocket Acceleration z sender
// by C Lyman
// May 2018
basic.showString("Z ACCEL SENDER")
radio.setGroup(10)
```

``||basic:forever||`` るーぷのなかでは、``z`` のかそくどがきろくされ、かずとしてむせんをこえてじゅしん @boardname@ におくられる。

``||radio:radio send number||`` ぶろっくは、``z`` ほうこうにかんじられたかそくどをおくるのにつかわれる。@boardname@ がうえをむいているとき、``z`` ほうこうはじょうげである。``x`` ほうこうはみぎとひだりである。``y`` ほうこうはまえとうしろである。そのかずは、おなじちゃんねるやぐるーぷのすべての @boardname@ におくられる。

```blocks
// forever loop to read z acceleration
basic.forever(() => {
    radio.sendNumber(input.acceleration(Dimension.Z))
})
```

### うけとりがわ @boardname@ こーど

このじゅしん @boardname@ は、``||basic:on start||`` いべんとをつかって、きどうしたときの @boardname@ のたいとるとむせんぐるーぷをせっていする。

1. MakeCode for @boardname@ をつかって、さいしょの @boardname@ をこーどしよう。
2. ぷろじぇくとに "Rocket Launch Receiver" となまえをつけよう。
3. ``||basic:on start||`` いべんとは、@boardname@ のたいとるときのうをすべておおもじでひょうじします。"ACCEL Z RECEIVER"。
4. ``||basic:on start||`` いべんとにこめんとをくわえよう: ぷろじぇくとのなまえ、さくしゃ、さくせいび。
5. さぎょうするばんごうやちゃんねるをあたえて、むせんぐるーぷをせっていしよう。(このれいではぐるーぷ10をつかいます。)
6. ``||serial:serial write line||`` は、てきすと ``"Acceleration"`` をおくるのにつかわれます。これにより MakeCode のしりあるぽーとがひらき、MakeCode のしみゅれーたーのしたにむらさきの **でーたをでばいすにひょうじ** ぼたんがあらわれます。このぼたんをくりっくすると、あつめたでーたのかんさつとだうんろーどができます。

```blocks
basic.showString("ACCEL Z RECEIVER")
radio.setGroup(10)
serial.writeLine("Acceleration")
```

``||radio:on received number||`` いべんとは、おくる @boardname@ からかずのあたいをよみとる。そのかずは、そののちへんすう ``receivedNumber`` にほぞんされる。さいごのぎょう、しりあるかきだしこまんどをつかって、てきすと ``"z"`` らべると ``receivedNumber`` へんすうのあたいを MakeCode におくりかえす。でーたは、1びょうに10から20かいさんぷるされておくられる。

```blocks
// onRadio receive & write z value to serial
radio.onReceivedNumber(function (receivedNumber) {
    serial.writeValue("z", receivedNumber)
})
```

## でーた ぶんせき

MakeCode のぐらふかされたさんぷるでーた:

![でーた びゅーあに ぐらふされた でーた](/static/courses/ucp-science/rocket-acceleration/graphed-data.jpg)

むらさきのだうんろーどぼたんをつかって、あつめてかんさつしたでーたをだうんろーどしよう。
だうんろーどした _data.csv_ ふぁいるのさんぷるでーた:

![すぷれっどしーとの すがた](/static/courses/ucp-science/rocket-acceleration/spreadsheet-view.jpg)

ひょうけいさんそふとで、ことなるほうほうででーたをぐらふにしてみよう。

## ろけっと はっしゃ びでお

でもんすとれーしょんの [ろけっとはっしゃ](https://drive.google.com/open?id=10h-uL7ajoS4_M7vZWW5LqdqSgt7PCj7Q) びでおをみよう。

## しつもん

1. ことなるかそくどのちからのまのかんけいをかんさつできるか?
2. @boardname@ ではかった ``x``、``y``、``z`` のかそくどのちからのまにちがいはあるか?
3. しんごうのつよさがよりつよくなるのはいつか?
4. びしょうじゅうりょくのそくていたんいはなにか。
5. ひょうけいさんそふとで、すうびょうとすうびょうかんをぐらふにすると、おこっていることのことなるえがえられるか?

## はってん

### じゆう らっかの かんし

@boardname@ がかずふぃーと、またはかずめーとるおとされたときにでーたをあつめるじっけんをじゅんびしよう。 

### ほかの かせつと じっけんを かんがえる

すけーとぼーどでのすけーとぱーくでのかそくどや、くるまのなかのようなほかのしゅるいのうごきについてしらべよう。ゆうえんちののりものはどうか?

## ~button /courses/ucp-science/rocket-acceleration/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Rocket Acceleration z Radios](https://drive.google.com/open?id=1IyhCPdYQevKh3kHNgukSxlgdvZIKuzmIBjLSRnFS36o)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

```package
radio
```