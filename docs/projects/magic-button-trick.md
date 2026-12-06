# まほうのぼたんのてじな 

## ~avatar avatar

@boardname@ のじりょくけいをつかってちかくのじしゃくをみつける、てじなをつくろう！

## ~

これは、ともだちをおどろかせることができるかんたんなてじなです！ @boardname@ の **A** ぼたんと **B** ぼたんのねんちゃくらべるをうごかすと、ぼたんがほんとうにいれかわったようにみえます。てじながえんじられるようすは、したのどうがでみよう。

## てじなの しくみ

ここでの **まほう** はほんとうにこーどのなかにあります。このてじなは、てのなかにかくしたじしゃくをつかって、@boardname@ にぼたんをいれかえるようつたえます。じしゃくが @boardname@ のちかくにあると、**A** ぼたんは **B** ぼたんのようにうごきはじめ、**B** ぼたんは **A** ぼたんのようにうごきはじめます。こうみょうだね！

## ひつような もの

このてじなにひつようなものは、@boardname@ と、てのなかにいるくらいちーさいじしゃくだけです。れいぞうこのじしゃくでもだいじょうぶだよ。

![](/static/mb/projects/magic-button-trick/magnets.jpg "じしゃく")

## すてっぷ 1: ぼたんが **A** と **B** を ひょうじするようにする

てじなじたいをこーどするまえに、ぼたん **A** をおすと 'A' が、ぼたん **B** をおすと 'B' がひょうじされるという、きたいどおりのぼたんのうごきをまずじつげんするひつようがあります：

```blocks
input.onButtonPressed(Button.A, function () {
    basic.showString("A")
})
input.onButtonPressed(Button.B, function () {
    basic.showString("B")
})
```

## すてっぷ 2: じりょくを はかる

@boardname@ のじりょくけいをつかってじしゃくをみつけます。**にゅうりょく** めにゅーの **... もっと** のぶぶんにある ``||input:magnetic force||`` ぶろっくをつかって、じしゃくが @boardname@ のとなりにあるかどうかをちぇっくします。つよさだけをはかりたいので、どろっぷだうんをかえて `strength` をえらびます：

```block
let force = input.magneticForce(Dimension.Strength)
```

## すてっぷ 3: じしゃくが ちかくに あるか しらべる

これで、@boardname@ のちかくのじりょくをそくていできます。そくていしたあたいがとてもおおきいかどうかをちぇっくできます。それはつよいじしゃくがちかくになければならないといういみです。 

じしゃくであそんだことがあれば、じしゃくにはきたとみなみの「きょく」とよくよばれる2つのはじがあることをしっているよね。じしゃくのどちらのはじが @boardname@ をむいているかによって、じりょくのそくていちはまいなすのすうじ（たとえば -100）かぷらすのすうじ（たとえば 100）のどちらかになります。しりたいのは、つよさがすくなくとも100かどうかだけです。まいなすかぷらすかはきにしないので、**けいさん** めにゅーの ``||math:absolute of||`` ぶろっくもつかって、こーどにまいなすのふごうをむしさせて、`-100` を `100` のようにあつかわせます。

だから、したのこーどでは、じばのつよさのよみとりあたいのぜったいちが `100` よりおおきいかをちぇっくして、そのちぇっくのけっかを ``isSwitched`` というあたらしいへんすうにほぞんします：

```blocks
let force = Math.abs(input.magneticForce(Dimension.Strength))
let isSwitched = force > 100
```
## すてっぷ 4: 「じしゃくが ちかく」ちぇっくを いつも うごかす

いまのところ、じしゃくがちかくにあることをみつけるこーどは1かいだけうごきます。``||basic:forever||`` るーぷのなかにいれて、じしゃくが @boardname@ にちかづくのをなんどもなんどもちぇっくしつづけるようにするひつようがあります。また、ぷろぐらむがはじまるときに ``isSwitched`` が `false` にせっていされていることもたしかめよう。

```blocks
let force = 0
let isSwitched = false
basic.forever(function () {
    force = Math.abs(input.magneticForce(Dimension.Strength))
    isSwitched = force > 100
})
```

## すてっぷ 5: じしゃくが ちかくに あるとき ぼたんを いれかえる

これで、いつでも ``isSwitched`` へんすうのあたいをちぇっくできて、そのあたいが `true` ならじしゃくがちかくにあることがわかります。それをつかってぼたんのうごきをかえて、てじなのこーどをかんせいさせよう。かくぼたんのこーどに ``||logic:if then else||`` ぶろっくをついかして、``isSwitched`` が `true` とひとしいときに、かくぼたんにひょうじされるものをいれかえるべきかちぇっくします：

```blocks
let force = 0
let isSwitched = false
basic.forever(function () {
    force = Math.abs(input.magneticForce(Dimension.Strength))
    isSwitched = force > 100
})

input.onButtonPressed(Button.A, function () {
    if (isSwitched) {
        basic.showString("B")
    } else {
        basic.showString("A")
    }
})
input.onButtonPressed(Button.B, function () {
    if (isSwitched) {
        basic.showString("A")
    } else {
        basic.showString("B")
    }
})
```

## すてっぷ 6: わざを れんしゅうする

あとは、じぶんの @boardname@ をぷろぐらむして、ともだちにみせるまえにてじなをなんかいかれんしゅうするだけです。らべるをいれかえたのちにともだちにぼたんをくりっくしてもらおう。てのなかにかくしたじしゃくをもっていないので、てじなはともだちにはききません！

## つくったひとについて

このぷろじぇくとは、べつめい [@MicroMonstersUK](https://twitter.com/MicroMonstersUK) の Brian と Jasmine Norman がきぞうしました。もっとおおくのぷろじぇくとは、YouTubeの [MicroMonsters](https://www.youtube.com/channel/UCK2DviDexh_Er2QYZerZyZQ) ちゅーとりあるちゃんねるでみられます。
