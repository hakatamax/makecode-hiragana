# じゅんびと てじゅん

## じゅんび

* かそくどのていぎをみなおして、にちじょうのそうちでかそくどせんさーがつかわれることなるつかいかたについてはなしあおう。
* MakeCode の ``||input:acceleration||`` ぶろっくをつかって、micro:bit が X、Y、Z じくにそったうごきをどのようにはかるかさぐろう。
* でーたろがーぶろっくをつかって、かそくどのあたいをあつめてほぞんするよう micro:bit をこーどしよう。
* すたーとらいんとふぃにっしゅらいんのあるれーすのばしょをつくろう。
* せいとをぐるーぷにわけて、ひーとでれーすしよう。
* micro:bit からでーたをだうんろーどして、けっかをぶんせきしよう。
* せいとのすこあをくらべて、しょうしゃがだれかをみよう。
* けっかについてふりかえろう。

## こーど

このぷろじぇくとは、micro:bit v2 でしかうごかないでーたろがーかくちょうきのうをつかう。

* あたらしいぷろじぇくとをつくる。
* つーるぼっくすの **かくちょうきのう** をくりっくして、でーたろがーかくちょうきのうをくわえる。

![でーたろがー かくちょうを えらぶ](/static/courses/ucp-science/spoon-race/extension.png)

**ちゅうい**: でーたろがーかくちょうきのうをつかうと、micro:bit せんさーからでーたをあつめて、micro:bit そうちのふぁいるにほぞんできます。このため、ちょうじかんのじっけんや、micro:bit がこんぴゅーたーからはなれているじっけんにてきしています。micro:bit v2 には 512 KB のふらっしゅめもりーがあるので、あつめるでーたのりょうにきをつけてください - せいげんにたっすると、それいじょうあつめられなくなります!

* 1びょうごとにでーたをきろくする - ``||loops:Loops||`` かてごりーから、``||loops:every 500ms||`` ぶろっくをわーくすぺーすにひきだそう。
* どろっぷだうんめにゅーをくりっくして、1びょう (1000みりびょう) にかえよう。

```blocks
loops.everyInterval(1000, function () {

})
```

* ``||datalogger:Data Logger||`` かてごりーから、``||datalogger:log data||`` ぶろっくを ``||loops:every 1000ms||`` ぶろっくのなかにどらっぐしよう。
* ``||datalogger:log data||`` ぶろっくで、ぷらす (+) あいこんを2かいくりっくして、ろぐにでーたふぃーるどを2つついかしよう。
* これらのつらになまえをつけよう: 3つのうごきのじくをあらわす "AX"、"AY"、"AZ" (または、"TiltLeftRight"、"TiltForwardBack"、"MoveUpDown" のような、よりせつめいてきななまえをつけてもよい)

```blocks
loops.everyInterval(1000, function () {
    datalogger.log(
        datalogger.createCV("AX", 0),
        datalogger.createCV("AY", 0),
        datalogger.createCV("AZ", 0)
    )
})
```

* ``||input:Input||`` かてごりーから、3つの ``||input:acceleration||`` ぶろっくを ``||datalogger:log data||`` ぶろっくのなかにどらっぐして、0 のあたいをおきかえよう。
* どろっぷだうんめにゅーをつかって、2ばんめと3ばんめの ``||input:acceleration||`` ぶろっくを y と z にかえよう。

```blocks
loops.everyInterval(1000, function () {
    datalogger.log(
        datalogger.createCV("AX", input.acceleration(Dimension.X)),
        datalogger.createCV("AY", input.acceleration(Dimension.Y)),
        datalogger.createCV("AZ", input.acceleration(Dimension.Z))
    )
})
```

micro:bit しみゅれーたーで、しみゅれーしょんされたでーたがみえはじめることにきづくだろう。**でーたをひょうじ** しみゅれーたーのぼたんをくりっくしよう。がめんの micro:bit のうえにまうすかーそるをうごかしてうごきをしみゅれーしょんし、1びょうごとにきろくされるかそくどせんさーのあたいがどのようにかわるかみよう。もどるぼたんをくりっくして、えでぃたーにもどろう。

![ろぐされた でーたつき しみゅれーた](/static/courses/ucp-science/spoon-race/simulator.png)

いまやかそくどせんさーのでーたをあつめているので、でーたしゅうしゅうをはじめてやめるほうほうがひつようだ。これをおこなうために、ふらぐをつかう。ふらぐはぶーるへんすうである - つまり、true か false のあたいしかもつことができない。ふらぐは、でんとうのすいっちのようにかんがえることができる - おんかおふのどちらかだ。そふとうぇあかいはつしゃは、せいひんのとくていのきのうをゆうこうにしたりむこうにしたりするために、きのうふらぐをよくつかう。

* ``||input:Input||`` かてごりーから、2つの ``||input:on button pressed||`` ぶろっくをわーくすぺーすにどらっぐしよう。
* ``||input:on button pressed||`` ぶろっくの1つで、どろっぷだうんめにゅーをくりっくしてぼたん B にかえよう。

```blocks
input.onButtonPressed(Button.A, function () {

})
input.onButtonPressed(Button.B, function () {

})
```

* ``||variables:Variables||`` かてごりーで、**へんすうをついかする** ぼたんをくりっくしよう。
* このへんすうに "IsLogging" となまえをつけて、Ok をおそう。
* ``||variables:Variables||`` かてごりーから、2つの ``||variables:Set IsLogging||`` ぶろっくをどらっぐして、``||input:on button A pressed||`` ぶろっくと ``||input:on button B pressed||`` ぶろっくに1つずつおとそう。
* ``||logic:Logic||`` かてごりーから、``||logic:true||`` ぶろっくをぼたん A の ``||variables:Set IsLogging||`` ぶろっくのなかにどらっぐして、0 をおきかえよう。
* ``||logic:Logic||`` かてごりーから、``||logic:false||`` ぶろっくをぼたん B の ``||variables:Set IsLogging||`` ぶろっくのなかにどらっぐして、0 をおきかえよう。

```blocks
let IsLogging = false
input.onButtonPressed(Button.A, function () {
    IsLogging = true
})
input.onButtonPressed(Button.B, function () {
    IsLogging = false
})
```

* ``||logic:Logic||`` かてごりーから、``||logic:if true then||`` ぶろっくを ``||loops:every 1000ms||`` ぶろっくのなかにひきだして、``||datalogger:log data||`` ぶろっくをかこもう。
* ``||variables:Variables||`` かてごりーから、``||variables:IsLogging||`` ぶろっくを ``||logic:if true then||`` ぶろっくのなかにどらっぐして、``||logic:true||`` をおきかえよう。

```blocks
let IsLogging = false
loops.everyInterval(1000, function () {
    if (IsLogging) {
        datalogger.log(
            datalogger.createCV("AX", input.acceleration(Dimension.X)),
            datalogger.createCV("AY", input.acceleration(Dimension.Y)),
            datalogger.createCV("AZ", input.acceleration(Dimension.Z))
        )
    }
})
```

さいごに、わたしたちの micro:bit がでーたをきろくしているしかくてきなしひょうをくわえよう。

* ``||basic:Basic||`` かてごりーから、``||basic:show icon||`` ぶろっくを、``||datalogger:log data||`` ぶろっくのすぐうえにある ``||logic:if true then||`` ぶろっくのなかにどらっぐしよう。
* あいこんのどろっぷだうんめにゅーをつかって、あなたにとってでーたきろくをあらわすがぞうをえらぼう。
* ``||basic:Basic||`` かてごりーから、``||basic:clear screen||`` ぶろっくをどらっぐして、``||basic:show icon||`` ぶろっくののちにおとそう。

でーたろがーのでふぉるとのふるまいは、あたらしいぷろぐらむを micro:bit にだうんろーどするまで、でーたろぐふぁいるにでーたをついかしつづけることであることにちゅういしよう。でーたろぐふぁいるからいぜんのでーたをすべてけしたいばあいは、``||datalogger:delete log||`` ぶろっくをくわえることができる。これにより、でーたしゅうしゅうをはじめるためにぼたん A をおすたびに、きぞんのでーたがすべてろぐからさくじょされる。

```blocks
let IsLogging = false
input.onButtonPressed(Button.A, function () {
    datalogger.deleteLog()
    IsLogging = true
})
```

かんせいしたこーどは、このようにみえるはずである:

```blocks
let IsLogging = false
input.onButtonPressed(Button.A, function () {
    datalogger.deleteLog()
    IsLogging = true
})
input.onButtonPressed(Button.B, function () {
    IsLogging = false
})
loops.everyInterval(1000, function () {
    if (IsLogging) {
        basic.showIcon(IconNames.SmallDiamond)
        basic.clearScreen()
        datalogger.log(
            datalogger.createCV("AX", input.acceleration(Dimension.X)),
            datalogger.createCV("AY", input.acceleration(Dimension.Y)),
            datalogger.createCV("AZ", input.acceleration(Dimension.Z))
        )
    }
})
```

さんぷるこーどふぁいる: https://makecode.microbit.org/_Ur50YwCAxeEf

A ぼたんをおしてでーたしゅうしゅうをはじめて、B ぼたんをおしてでーたしゅうしゅうをやめることで、しみゅれーたーでためしてみよう。

![しみゅれーたで うごく でーた しゅうしゅう](/static/courses/ucp-science/spoon-race/sim-data.gif)

こーどを micro:bit にだうんろーどして、それから micro:bit をでんちぱっくにつなごう。

## れーす しよう!

micro:bit をこーどしたのち、すぷーんのうえにくみたてよう。そのままおくこともできるし、すぷーんではこびやすくするためになんらかのきゃりあをつくることもできる。A と B のぼたんにあくせすできることだけはたしかめよう。

Go きっとについてくる micro:bit のかみほるだー:

![micro:bitと かみの ほるだーつきの すぷーん](/static/courses/ucp-science/spoon-race/spoon-1.jpg)

micro:bit をたまごにとりつける:

![micro:bitに たまごが ついた すぷーん](/static/courses/ucp-science/spoon-race/spoon-2.jpg)

ゆるくはこぶ:

![micro:bitだけの すぷーん](/static/courses/ucp-science/spoon-race/spoon-3.jpg)

れーすのじゅんびができたら、ぼたん A をおしてれーすをはじめて、ぼたん B をおしてれーすをおえよう。micro:bit からでーたをだうんろーどできるまで、ぼたんをふたたびおさないようにしよう。

## でーたを ぶんせきする

れーすののち、USB けーぶるをつかって micro:bit をこんぴゅーたーにふたたびつなごう。ふぁいるえくすぷろーらーをつかって、MICROBIT どらいぶへいき、**MY_DATA.htm** ふぁいるをだぶるくりっくしよう。

![MY_DATA.HTM ふぁいるを みつけるところ](/static/courses/ucp-science/spoon-race/my-data-htm.png)

れーすのでーたをおもてのけいしきでみることになる。

![MY_DATA.HTM ふぁいるを ひょうとして みるところ](/static/courses/ucp-science/spoon-race/my-data-table.png)

でーたのしかくてきなぷれびゅーをみるためにくりっくすることもできる。

![MY_DATA.HTM ふぁいるを ぐらふとして みるところ](/static/courses/ucp-science/spoon-race/my-data-graph.png)

だうんろーどぼたんをくりっくして、でーたを **microbit.csv** ふぁいるにだうんろーどし、それから Excel でひらこう。X じくにじかんをとって、でーたおもてのおれせんぐらふをつくろう。

![xじくの おれせん ぐらふつき すぷれっどしーと](/static/courses/ucp-science/spoon-race/spreadsheet-1.png)

つぎのけいさんをおこなおう:

* けいかじかんをけいさんする: おわりじかん – はじまりじかん

![けいか じかんの すぷれっどしーと](/static/courses/ucp-science/spoon-race/spreadsheet-2.png)

* AX、AY、AZ つらのかそくどのあたいのさをけいさんする: さいだいち – さいしょうち

![かそくどの さいだい/さいしょうの さの すぷれっどしーと](/static/courses/ucp-science/spoon-race/spreadsheet-3.png)

* 3つのうごきのじくのへいきんをけいさんする: へいきん(AX, AY, AZ)

![3じくの うごきの へいきんの すぷれっどしーと](/static/courses/ucp-science/spoon-race/spreadsheet-4.png)

* かくせいとのじかんと、うごきのけっかのへいきんのひろがりをおもてでくらべよう。じかんがいちばんみじかく、かそくどのへいきんのひろがりがいちばんちーさいせいとがれーすのしょうしゃだ!

![じかんと へいきんの ばらつきの すぷれっどしーと](/static/courses/ucp-science/spoon-race/spreadsheet-5.png)


さんぷるけっかでーたをみよう: https://aka.ms/SpoonRaceExcel

## ふりかえり

じっけんのけっかについてはなしあおう:

* いちばんせいこうしたれーさーにはどのようなぱたーんがあったか?
* でーたしゅうしゅうがしっぱいしたばあいはあったか?
* どのれーすにもはずれあたいのでーたてんはあったか?
* それはなにをしめしているかのうせいがあるか?
* しょうりのじょうけんをけいさんするほかのほうほうはあるか?

## ~button /courses/ucp-science/spoon-race/resources
つぎ: しりょう
## ~

```package
datalogger
```
