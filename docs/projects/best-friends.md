# なかよし

## @description ほかの ぷれいやーの なかから 「しんゆう」を みつける げーむ

## ~ avatar

ともだちは そこに いる。めっせーじを おくって、しんゆうを みつけよう！

## ~

![ともだちへの めっせーじを おくっている ところ](/static/mb/projects/best-friends.png)

こえが だせなく なってしまった。ああ、たいへん！でも、しずかでも あたらしい ともだちは つくれる。あたらしい はっけんが あった、むせんそうしんだ。やった！これからは、めっせーじを おくったり うけとったりして、ぐるーぷの なかで ともだちに なれる あいてを みつけなければ ならない。

## げーむで あそぶ

「しんゆう」げーむは、くらすの せいと ぜんいんや ぱーてぃー げーむのように、たくさんの にんと あそぶ。ぜんいんが さいしゅうてきに じぶんの しんゆうを みつけられるよう、ぷれいやーの かずは ぐうすうだ。@boardname@ で むせんを つかう ときは、_ぐるーぷ_ ばんごうで そうじゅしんする。これは ちゃんねるばんごうのような ものだ。しんゆうの ぺあ それぞれに、せんようの ぐるーぷばんごうが ある。

### ぐるーぷばんごうを きめる

すべての ぷれいやーの ために、ぐるーぷばんごうを かく ちいさな かみを よういする。おなじ ぐるーぷばんごうを、`1` から はじめて、2まいの かみに かく。つぎに、つぎの ぐるーぷばんごう `2` を もう 2まいに かく。ぜんぶの かみに ばんごうが かけるまで、2まいずつ つぎの ぐるーぷばんごうを かきつづける。すべての かみを はこ、ふくろ、ばけつ、または ほかの ようきに いれて、かく ぷれいやーに 1まい ひかせる。ぷれいやーは じぶんの ぐるーぷばんごうを つかって げーむを こーでぃんぐする。

### ともだちを さがす

むせん ぐるーぷばんごうは、あたらしい ともだちを みつける てだすけを する。あいても じぶんと おなじ ばんごうを もっている。また、むせんの そうしんしゅつりょくを `1` に せっていすると、めっせーじが おくられる きょりは やく 1 ふぃーとなので、めっせーじを うけとろうとしている にんの ちかくに いるように しよう。

**A** を おすと、ぷろぐらむは すうじの `1` を おくり、**B** を おすと、`2` を おくる。つぎの ひょうじの てがかりに したがって、ともだちから めっせーじを うけとることも できなければ ならない:

* はじめに、はんぶんの はーとを ひょうじする。
* `1` の すうじを うけとったら、えがお (ともだち) を ひょうじする。
* `2` の すうじを うけとったら、はーと (しんゆう) を ひょうじする。

```sim
let toggleIcon = false
basic.forever(function () {
    basic.showLeds(`
        . # . . .
        # # # . .
        # # # . .
        . # # . .
        . . # . .
        `)
    basic.pause(1000)
    if (toggleIcon) {
        basic.showIcon(IconNames.Heart)
    } else {
        basic.showIcon(IconNames.Happy)
    }
    toggleIcon = !(toggleIcon)
    basic.pause(500)
})
```

## げーむを こーどしよう

### ぐるーぷと つよさを せっとする

``||radio:Radio||`` から ``||radio:radio set transmit power||`` ぶろっくを とりだして、``||basic:on start||`` の なかに いれる。しゅつりょくれべるを `1` に せっていする。``||radio:radio set group||`` を とりだして、``||radio:radio set transmit power||`` の すぐ うしろに おく。ぐるーぷばんごうを、わりあてられた ばんごうに かえる。

```blocks
radio.setTransmitPower(1)
radio.setGroup(212)
```

### さいしょの ひょうじょう

さいしょは、まだ ともだちが みつかっていない。だから、それを しめす さいしょの ひょうじょうが ひつようだ。その ひょうじょうを はんぶんの はーとに しよう。``||basic:Basic||`` から ``||basic:show leds||`` ぶろっくを とりだして、``||basic:on start||`` ぶろっくの なかにも いれよう。LED で はんぶんの はーとを えがこう。

```blocks
radio.setTransmitPower(1)
radio.setGroup(212)
basic.showLeds(`
    . # . . .
    # # # . .
    # # # . .
    . # # . .
    . . # . .
    `)
```

### なかよく しよう

ちかくに いる ぷれいやーと ともだちに なりたいと きめたら、`1` を おくってみる。``||input:Input||`` から ``||input:on button A pressed||`` を とりだす。もういちど ``||radio:Radio||`` に いって、``||radio:radio send number||`` を とりだす。``||input:on button A pressed||`` の なかに おく。おくる すうじを `1` に する。

```blocks
input.onButtonPressed(Button.A, function () {
    radio.sendNumber(1)
})
```

ちかくに いる ぷれいやーと しんゆうに なりたいと おもったら、すうじの `2` を おくってみよう。すでに わーくすぺーすに ある ``||input:on button A pressed||`` ぶろっくを こぴーする (みぎくりっくして **Duplicate** を えらぶ)。あたらしい ぶろっくで、ぼたんを **A** から **B** に かえる。``||radio:radio send number||`` で おくる すうじを `2` に せっていする。

```blocks
input.onButtonPressed(Button.B, function () {
    radio.sendNumber(2)
})
```

### ともだちに なれた？

ちかくに いる にんが ともだちなら、わりあてられた むせん ぐるーぷで すうじの `1` か `2` を うけとる。``||radio:radio on received receivedNumber||`` ぶろっくを つかって、べつの ぷれいやーからの ともだち めっせーじを うけとろう。``||radio:Radio||`` の なかで みつけて、わーくすぺーすに おこう。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
})
```

じぶんの ぐるーぷで めっせーじを うけとったら、その めっせーじの すうじが、あいての ぷれいやーが ともだちか しんゆうかを かくにんする ひつようが ある。``||logic:Logic||`` から ``||logic:if then else||`` ぶろっくを とりだして、うけとり ぶろっくの なかに おく。``||logic:Logic||`` に もどって、``||logic:0 = 0||`` じょうけんを とりだす。それを、``||logic:if then else||`` の ``||logic:if||`` の のちに おく。 

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (0 == 0) {
    } else {

    }
})
```

``||variables:receivedNumber||`` へんすうを ``||radio:radio on received receivedNumber||`` から ひっぱってきて、``||logic:0 = 0||`` の さいしょの すろっとに いれる。2ばんめの すろっとの `0` を `1` に かえる。


```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 1) {

    } else {

    }
})
```

``||logic:else||`` の かぶにある **(+)** を くりっくして、もう 1つ じょうけんを ひらく。``||logic:receivedNumber = 1||`` を こぴーして、その ぶろっくを ``||logic:else if||`` の じょうけんの なかに おく。その ぶろっくの すうじを `1` から `2` に かえる。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 1) {

    } else if (receivedNumber == 2) {

    } else {

    }
})
```

``||logic:if then||`` せくしょんの なかに、``||basic:Basic||`` から ``||basic:show icon||`` を いれる。あいこんを ``Smiley Face`` に せっていして、ともだちだという いみに する。その ぶろっくを こぴーするか、べつの ``||basic:show icon||`` を とりだして ``||logic:else if||`` せくしょんに いれる。その あいこんを ``Heart`` に かえて、しんゆうだという いみに する。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 1) {
        basic.showIcon(IconNames.Happy)
    } else if (receivedNumber == 2) {
        basic.showIcon(IconNames.Heart)
    } else {

    }
})
```

さいごの ``||logic:else||`` せくしょんは ひつようないので、さいごの ``||logic:else||`` の よこにある **(-)** を くりっくして かくそう。

```blocks

radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 1) {
        basic.showIcon(IconNames.Happy)
    } else if (receivedNumber == 2) {
        basic.showIcon(IconNames.Heart)
    }
})
```

### ともだちに なれた！

げーむの じゅんびが できた！さあ、ともだちを みつけに いこう。ともだちに なりたい？それとも しんゆうに なりたい？

```package
radio
```