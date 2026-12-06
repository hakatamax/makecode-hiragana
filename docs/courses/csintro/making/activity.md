# 活動: プログラムをインストールする

**micro:bit かつどう:** micro:bit に Microsoft MakeCode ぷろぐらむをいんすとーるする

**もくひょう:** MakeCode つーるからぷろぐらむをだうんろーどするほうほうをまなぶこと。

**がいよう:** Microsoft MakeCode でかんたんなぷろぐらむをさくせいし、USB けーぶるをつかって micro:bit にだうんろーどします。

このかつどうには、micro:bit、micro-USB けーぶる、こんぴゅーたー、ばってりーぱっくがひつようです。

![micro:bit きっと](/static/courses/csintro/making/microbit-kit.jpg)

ぶらうざうぃんどうで [makecode.com](https://makecode.com) をひらき、micro:bit こーどえでぃたーをせんたくしよう

![micro:bit かーど あいこん](/static/courses/csintro/making/microbit-card-icon.png)

``||basic:Basic||`` つーるぼっくすかてごりからぶろっくをどらっぐして、このぷろぐらむをつくろう。``||basic:show icon||`` ぶろっくと ``||basic:pause||`` ぶろっくを ``||basic:forever||`` るーぷにいれよう。かく ``||basic:pause||`` のじかんに `5000` とにゅうりょくしよう。1つのあいこんを ``Happy`` のかおに、もう1つを ``Sad`` のかおにせっていしよう。かおのくりかえししりーずがひょうじされます:


```blocks
basic.forever(() => {
   basic.showIcon(IconNames.Happy)
   basic.pause(5000)
   basic.showIcon(IconNames.Sad)
   basic.pause(5000)
})
```

えでぃたーのかぶで、ぷろじぇくとに「Happy Sad Face」となまえをつけ、でぃすくあいこんをくりっくしてぷろじぇくとをほぞんしよう。

![ふぁいるを ほぞん](/static/courses/csintro/making/happy-sad-file.jpg)

つぎに、**ほーむ** をくりっくしてほーむがめんにもどろう。

ほーむがめんの **まい ぷろじぇくと** のみぎがわで、**いんぽーと** ぼたんをくりっくし、つぎにいんぽーとだいあろぐで **ふぁいるをいんぽーと** をくりっくしよう。まえのすてっぷでこんぴゅーたーにほぞんしたふぁいるをせんたくしよう。

![いんぽーと ぼたん](/static/courses/csintro/making/import-button.png)

![ふぁいるを いんぽーと](/static/courses/csintro/making/import-file.png)

ぷろぐらむは MakeCode でふたたびつぎのようにみえるはずです:

```blocks
basic.forever(() => {
   basic.showIcon(IconNames.Happy)
   basic.pause(5000)
   basic.showIcon(IconNames.Sad)
   basic.pause(5000)
})
```

## Microsoft MakeCodeツアー

* **しみゅれーたー**** - がめんのひだりがわに、micro:bit でじっこうされるぷろぐらむがどのようにみえるかをしめすかそう micro:bit がひょうじされます。これはでばっぐや、ぷろぐらむじっこうへのそくじのふぃーどばっくにやくたちます。
* **つーるぼっくす** - がめんのちゅうおうには、さまざまなかてごりがあり、それぞれにみぎがわのぷろぐらみんぐわーくすぺーすにどらっぐできるぶろっくがたすうふくまれています。 
* **わーくすぺーす** - がめんのみぎがわは、ぷろぐらむをさくせいするぷろぐらみんぐわーくすぺーすです。ぷろぐらむはこのりょういきでぶろっくをくみあわせてこうちくされます。

![IDE つあー](/static/courses/csintro/making/ide-tour.png)

ここできょうちょうされているきのうは:

1. **ほーむがめん** にいどうしてあたらしいぷろじぇくとをかいしするか、きぞんのぷろじぇくとをひらく
2. **しみゅれーたー** は、@boardname@ でじっこうしたときのぷろぐらむのみためをしめす
3. しみゅれーたーぺいんを **かくす** または **ひょうじする**
4. **ぶろっく** または **JavaScript** のどちらかでぷろぐらむする
5. ぷろぐらむをこうちくするぷろぐらみんぐ **わーくすぺーす**
6. ぶろっく **つーるぼっくす**
7. ぷろぐらむを @boardname@ に **だうんろーど** する
8. ぷろじぇくとになまえをつけてこんぴゅーたーに **ほぞん** する

ぶろっくのいろはそのかてごりをしきべつします。じょうきのぷろぐらむをこうせいするぶろっくはすべて、**きほん** つーるぼっくすかてごりのもので、みずいろです。

## MakeCodeプログラムをmicro:bitにダウンロードする

ふぁいるを micro:bit にだうんろーどするには、micro-USB けーぶるをつかってこんぴゅーたーの USB ぽーとにせつぞくするひつようがあります。micro:bit は USB せつぞくをつうじてこんぴゅーたーからでんりょくをうけとります。または、にんいのばってりーぱっくをせつぞくすれば、こんぴゅーたーからぬいたあとでもきのうできます。せつぞくすると、micro:bit は USB ふらっしゅどらいぶのようにこんぴゅーたーにひょうじされます。

![USB せつぞく](/static/courses/csintro/making/microbit-usb.jpg)

MakeCode がめんのひだりしたにあるむらさきいろのだうんろーどぼたんをくりっくしよう。これにより、ぶらうざがだうんろーどをほぞんするようにせっていされているばしょに、ふぁいるがこんぴゅーたーにだうんろーどされます。

![だうんろーど ぼたん](/static/courses/csintro/making/download-button.png)

ぷろぐらむを micro:bit にいどうするには、だうんろーどした「microbit-xxxx.hex」ふぁいるを、ふらっしゅどらいぶにふぁいるをこぴーするように MICROBIT どらいぶにどらっぐしよう。ぷろぐらむがこぴーされ、micro:bit ですぐにじっこうがはじまります。

![micro:bit どらいぶ](/static/courses/csintro/making/microbit-drive.jpg)

micro:bit はいちどに1つのぷろぐらむをほじします。べつのぷろぐらむをこぴーするまえに micro:bit からふぁいるをさくじょするひつようはありません。あたらしいふぁいるがふるいものとおきかわります。

つぎのぷろじぇくとでは、ばってりーぱっく (たん4でんち2ほんをしよう) をしろいこねくたーをつかって micro:bit にとりつけよう。そうすれば、こんぴゅーたーにせつぞくしなくてもせっけいにくみこめます。

![でんちぱっく](/static/courses/csintro/making/battery-pack.jpg)
