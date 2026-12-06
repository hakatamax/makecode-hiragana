# じゅんびと てじゅん

## じゅんび

1. じっけんをけいかくし、せっけいする。
2. でーたしゅうしゅうのぶんしょをけいかくし、せっけいする。
3. @boardname@ をぷろぐらむする。
4. ことなるでーたしゅうしゅうのばめんでじっけんする。 

## こーど

このぷろじぇくとは、[でーたしゅうしゅう - せんたくし 3](/courses/ucp-science/data-collection/setup-procedure) でせつめいされたように、MakeCode をつかってでーたをあつめてきろくするために、2つの @boardname@ をつかう。

### おくりがわ @boardname@ こーど

1. MakeCode for Microbits をつかって、さいしょの @boardname@ をこーどしよう。
2. ぷろじぇくとに “Gravity Sender” となまえをつけよう。
3. ``||basic:on start||`` いべんとは、@boardname@ のたいとるときのうをすべておおもじでひょうじします。`"GRAVITY SENDER"`。
5. 「radio set group」をつかってむせんぐるーぷをせっていしよう。りょうほうの @boardname@ におなじむせんぐるーぷがひつようです。

```blocks
basic.showString("GRAVITY SENDER")
radio.setGroup(99)
```
#### でーたを おくる

6. ``||basic:forever||`` いべんとは、かそくどの「つよさ」をつねにかんさつし、おなじむせんぐるーぷでむせんしんごうをうけとっているかもしれないほかの @boardname@ にあたいをおくります。
7. かそくどぶろっくのぷるだうんめにゅーをひらいて、``x`` のあたいを ``strength`` のあたいにかえよう。これにより、かそくどの x、y、z のじげんが1つのあたいにさいだいかされます。
8. でーたがおくられていることをしめすために、``||led:toggle||`` ぶろっくをくわえよう。

```blocks 
basic.showString("GRAVITY SENDER")
radio.setGroup(99)
basic.forever(() => {
    radio.sendNumber(input.acceleration(Dimension.Strength))
    led.toggle(0, 0)
})
```

### うけとりがわ @boardname@ こーど

1. MakeCode をつかって、2ばんめの @boardname@ をじゅんびしてこーどしよう。
2. この @boardname@ は、USB けーぶると MakeCode でこんぴゅーたーにつながったままになり、うけとるでーたをかんさつします。
3. ぷろじぇくとに “Gravity Receiver” となまえをつけよう。
4. ``||basic:on start||`` いべんとは、@boardname@ のたいとるときのうをすべておおもじでひょうじします。`"GRAVITY RECEIVER"`。
6. ``||radio:radio set group||`` をつかってむせんぐるーぷをせっていしよう。りょうほうの @boardname@ におなじむせんぐるーぷがひつようです。

```blocks 
basic.showString("GRAVITY RECEIVER")
radio.setGroup(99)
```

#### うけとり いべんとを こーどする

7. ``||radio:on received number||`` いべんとは、むせんぐるーぷからのむせんしんごうをつねにかんさつします。
8. ぐるーぷからあたいをうけとると、それは ``gravity`` へんすうにほぞんされます。
9. ``||serial:serial write Value||`` は、USB けーぶるをこえて MakeCode に2つのでーたをおくりかえします。さいしょにらべる `"gravity"` をおくり、それからさいしょの @boardname@ のかそくどのほうほうからじゅうりょくとしてうけとったあたいをおくります。 
10. でーたをうけとっていることをしめすために、``||led:toggle||`` をくわえよう。``x`` を `1` にかえて、べつの LED がてんめつするようにしよう。

```blocks
basic.showString("GRAVITY RECEIVER")
radio.setGroup(99)
radio.onReceivedNumber(function (receivedNumber) {
    serial.writeValue("gravity", receivedNumber)
    led.toggle(1, 0)
})
```

## でーたを かんしする

1. MakeCode からさいしょの @boardname@ にだうんろーどされた @boardname@ のこーどと、つながった USB けーぶるで、さいしょの @boardname@ からでーたをうけとりはじめます。
2. MakeCode のしみゅれーたーのしたに、むらさきのりんかくのぼたん「Show data Device」があらわれます。
 
3. **でーたをでばいすにひょうじ** ぼたんをくりっくすると、みぎにうぃんどうがひらき、うけとっているじゅうりょくでーたのあたいとぐらふがひょうじされます (ぐらふのおちこみは、@boardname@ をくうちゅうに3かいなげたものです)。
 
4. あかくきょうちょうされたはこのなかの **だうんろーど** ぼたんは、きろくされたでーたのさいごのやく20びょうを CSV ふぁいるとしてだうんろーどできます。

![なげた せんさー でーた](/static/courses/ucp-science/gravity/toss.png)
 
きろくされたでーたが CSV ひょうけいさんふぁいるとしてだうんろーどされると、それは ``data.csv`` となづけられる (それはふつう、ひょうけいさんそふとでひらくが、ときどきひらかず、みつけるのがむずかしくなることがある。``C:\`` どらいぶのけんさくがひつようかもしれない)。

![なげた せんさー でーた](/static/courses/ucp-science/gravity/export.png)

ついかのぶんせきとぐらふかは、ひょうけいさんそふとでおこなうことができる。

## でーた しゅうしゅう

じっけんからでーたをあつめるほうほうはいくつかある。いちばんかんたんなのは、でーたを LED がめんにひょうじさせて、でーたをかみにてできろくすることである。でーたは MakeCode をつかってあつめることもできる。3ばんめのほうほうは、2つの @boardname@ をつかって、1つがでーたをかんさつし、それからけっかを2ばんめにむせんでおくることで、えんかくででーたをあつめることができる。 

でーたしゅうしゅうについてのついかじょうほうは、[でーたしゅうしゅう](/courses/ucp-science/data-collection) れっすんをみよう。

## はってん

### おとなみ せんさー

おとは、Microbit のかそくどせんさーでけんしゅつできるしんどうをひきおこす。むせんしんごうをつかって2つの @boardname@ をつなごう ([でーたしゅうしゅう - せんたくし 3](/courses/ucp-science/data-collection/setup-procedure) をみよう)。「Gravity Sender」 @boardname@ は、すぴーかーのうえやちかくにおくことができる。それは「Gravity Receiver」 @boardname@ にしんごうをおくり、それは MakeCode につなぐことができる。「Gravity Receiver」 @boardname@ がじゅうりょくのかずをうけとると、それは ``serial.writeValue("gravity", gravity)`` めそっどをつかって、かんさつでーたしゅうしゅうにおくられる。おとは、**でーたをでばいすにひょうじ** でかんさつできる。 

![おとの しんどう](/static/courses/ucp-science/gravity/soundvibrations.png)

### じしん けんちき

じしんは、Microbit のかそくどせんさーでけんしゅつできるしんどうをひきおこす。「Gravity Sender」 @boardname@ をたいらなひょうめんにおいて、かそくどのちいさなへんかを「かんじ」させることで、じしんやちきゅうのほかのしんどうをけんしゅつできる。むせんしんごうをつかって2つの @boardname@ をつなごう ([でーたしゅうしゅう - せんたくし 3](/courses/ucp-science/data-collection/setup-procedure) をみよう)。「Gravity Sender」 @boardname@ は、すぴーかーのうえやちかくにおくことができる。それは「Gravity Receiver」 @boardname@ にしんごうをおくり、それは MakeCode につなぐことができる。「Gravity Receiver」 @boardname@ がじゅうりょくのかずをうけとると、それは ``serial.writeValue("gravity", gravity)`` めそっどをつかって、かんさつでーたしゅうしゅうにおくられる。ちきゅうにつながったぶったいのうごきは、**でーたをでばいすにひょうじ** でかんさつできる。うけとったじゅうりょくのへんかをけんしゅつするじょうけんぶんをじっそうして、うごきのへんかがけんしゅつされたときにけいほうとして「おんがく」のおとをさいせいすることもできる。

![じしんの ゆれ](/static/courses/ucp-science/gravity/earthquake.png)

### すけーと ぱーくの でーた、または Pinewood Derby 

@boardname@ をつかって、すけーとぱーくのすけーたーや、Pinewood Derby のくるまのようなさかをくだるかそくどのでーたをきろくしよう。 

## ~button /courses/ucp-science/gravity/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Gravity, Motion, and Waves](https://drive.google.com/open?id=1Z8S-W3n1jX6drC8ALj8Wh1Rjc0CyP0Afs3acnIjDYes)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

```package
radio
```