# あかしんごう あおしんごう

これは ていばんの 「あかしんごう、あおしんごう」げーむで、1にんが かそうの しんごうきに なり、ほかの ぷれいやーに とまるか すすむかの しじを だす。

## あそびかたの るーる

いまの しんごうきやくに えらばれた ぷれいやーは 「あおしんごう！」と いって、ほかの ぷれいやーから せを むける。ほかの ぷれいやーは、げーむの はじめに きめた きょりから しんごうきやくの ぷれいやーに ちかづき、ふろうとする。しんごうきやくの ぷれいやーは、いつでも 「あかしんごう！」と いって、ほかの ぷれいやーの ほうを ふりむくことが できる。しんごうきやくの ぷれいやーが、まだ うごいている にんを みつけたら、その にんを してきし、その にんは あたらしい げーむが はじまるまで あそべなくなる。しんごうきやくの ぷれいやーは、あかしんごう・あおしんごうの さいくるを くりかえす。ほかの ぷれいやーの だれかが、「あかしんごう！」と いって ふりむく まえに しんごうきやくの ぷれいやーに ふることが できたら、いまの しんごうきやくの ぷれいやーは こーすの はじめに いどうし、その ぷれいやーが しんごうきやくに なる。げーむは、しんごうきやくの ぷれいやーだけが のこるまで つづく。

この げーむの りめいくでは、@boardname@ と その むせん、そして かそくどせんさーをつかって、これらの るーるを まもらせる！

### ~ hint

### まるちえでぃたー

この ぷろじぇくとは、むせんを つかって ほかの @boardname@ に じょうたいを つうしんする。2ばんめの @boardname@ が むせん めっせーじを おくられた ときに どう はんのうするか しっていると やくたつ。
まるちえでぃたー きのうを つかって、2つの むせん ぷろぐらむを こーでぃんぐして てすとできる。**https://makecode.com/multi** を ひらくと、micro:bit えでぃたーを 2つ なべて きどうできる。

### ~

## しんごうきを つくる

しんごうきの @boardname@ で うごく こーどから はじめよう。この こーどは ほかの ぷれいやーには つかわないで！

### じょうたい

``GREENLIGHT`` と ``REDLIGHT`` と よばれる、2つの _じょうたい_、つまり げーむの じょうたいを ていぎする。``state`` という へんすうが げんざいの げーむの じょうたいを ほぞんする。しんごうきやくの ぷれいやーが ``A`` を おすと、げーむは 「あおしんごう」もーどに なる。``B`` を おすと、じょうたいは 「あかしんごう」もーどに なる。
すべての げーむ ぷれいやーの むせん ぐるーぷは ``1`` に せっていされている。ぷれいやーの こーどでも おなじ ぐるーぷを せっていする。

```blocks
let REDLIGHT = 0
let state = 0
let GREENLIGHT = 0
GREENLIGHT = 1
REDLIGHT = 2
radio.setGroup(1)
```

### つうしん

``||basic:forever||`` るーぷが げーむの じょうたいを ほうそうして、ぷれいやーが ずっと うけとり つづけられるようにする。

```blocks
let state = 0
basic.forever(function () {
    radio.sendNumber(state)
})
```

### あかしんごう、あおしんごう

ぼたん ``A`` と ``B`` が おされた ときに こーどを じっこうするには、``||input:on button pressed||`` ぶろっくを つかう。
``A`` が おされると、げーむは ``GREENLIGHT`` もーどに なる。``B`` が おされると、じょうたいは
``REDLIGHT`` もーどに なる。げんざいの げーむの じょうたいを ひょうじするために、``||basic:show icon||`` も つかう。

```blocks
let REDLIGHT = 0
let state = 0
let GREENLIGHT = 0
input.onButtonPressed(Button.A, function () {
    state = GREENLIGHT
    basic.showIcon(IconNames.Yes)
})
input.onButtonPressed(Button.B, function () {
    state = REDLIGHT
    basic.showIcon(IconNames.No)
})
```

### しんごうきの こーど

ぜんぶ あわせると、しんごうきの こーどは こうなる:

```blocks
let REDLIGHT = 0
let state = 0
let GREENLIGHT = 0
input.onButtonPressed(Button.A, function () {
    state = GREENLIGHT
    basic.showIcon(IconNames.Yes)
})
input.onButtonPressed(Button.B, function () {
    state = REDLIGHT
    basic.showIcon(IconNames.No)
})
state = 0
GREENLIGHT = 1
REDLIGHT = 2
radio.setGroup(1)
basic.forever(function () {
    radio.sendNumber(state)
})
```

### ~ hint

この ぷろぐらむには ``stoplight`` のような なまえを つけて、ぷれいやーの ぷろぐらむと こんどうしないように しよう！

### ~

### げーむを かいりょうしよう

* げーむが ``GREENLIGHT`` もーどの かん、``||music:ring tone||`` を つかって おとを ならす。
* さーぼを とりつけて、げーむの じょうたいに あわせて うでを うごかす。

## ぷれいやーたち

ほかの ぷれいやーの こーどは、しんごうきの じょうたいを ききとる ひつようが ある。

### じょうたい

まず、じょうたいの ていすう ``GREENLIGHT`` と ``REDLIGHT`` を ふたたび ていぎし、むせん ぐるーぷを ``1`` に せっていする。 
げーむの じょうたいを ほぞんする ``state`` へんすうも ついかする。

```blocks
let REDLIGHT = 0
let state = 0
let GREENLIGHT = 0
GREENLIGHT = 1
REDLIGHT = 2
radio.setGroup(1)
```

### つうしん

``||radio:on received number||`` ぶろっくを つかって、しんごうきの じょうたいを ``state`` へんすうに ほぞんする。

```blocks
let state = 0
radio.onReceivedNumber(function (receivedNumber) {
    state = receivedNumber
})
```

### ひょうじ

``||basic:forever||`` るーぷのなかで、げーむの じょうたいに おうじて ことなる あいこんを ひょうじする。``||logic:if||`` と
``||basic:show icon||`` ぶろっくを つかって げーむの じょうたいを ひょうじしよう。

```blocks
let REDLIGHT = 0
let state = 0
let GREENLIGHT = 0
basic.forever(function () {
    if (state == GREENLIGHT) {
        basic.showIcon(IconNames.Yes)
    } else if (state == REDLIGHT) {
        basic.showIcon(IconNames.No)
    }
})
```

### うごきの ちぇっく

``state`` が ``REDLIGHT`` と ひとしい ばあい、ぷれいやーが うごいていないか かくにんする ひつようが ある。 
ここで かそくどせんさーの でばんだ。かそくどせんさーは、@boardname@ に くわわる ちからを はかる。
ぷれいやーが うごくと、かそくどせんさーは @boardname@ に くわわる ちいさな ちからを けんちする かのうせいが たかい。
いつでも、じゅうりょくは @boardname@ に くわわっているので、せいしときの かそくどの つよさは いつも ``1000`` mg の ちかくだ。
かそくどの つよさが その あたいから おおきく はなれている ばあい、たとえば ``1100`` や ``900`` の ばあい、ぷれいやーが うごいていると かんがえられる。これを けいさんするには、つぎの しきを つかう:

```
movement = | acc strength - 1000 |
```

その けいさんほうほうが わかったので、こーどに かえよう。

```blocks
let REDLIGHT = 0
let state = 0
let GREENLIGHT = 0
let movement = 0
basic.forever(function () {
    if (state == REDLIGHT) {
        movement = Math.abs(input.acceleration(Dimension.Strength) - 1000)
        if (movement > 100) {
            game.gameOver()
        }
    }
})
```

### ぷれいやーの こーど

ぜんぶ あわせると、ぷれいやーの こーどは こうなる:

```blocks
let movement = 0
let REDLIGHT = 0
let state = 0
let GREENLIGHT = 0
radio.onReceivedNumber(function (receivedNumber) {
    state = receivedNumber
})
GREENLIGHT = 1
REDLIGHT = 2
radio.setGroup(1)
basic.forever(function () {
    if (state == GREENLIGHT) {
        basic.showIcon(IconNames.Yes)
    } else if (state == REDLIGHT) {
        basic.showIcon(IconNames.No)
    }
})
basic.forever(function () {
    if (state == REDLIGHT) {
        movement = Math.abs(input.acceleration(Dimension.Strength) - 1000)
        if (movement > 100) {
            game.gameOver()
        }
    }
})
```

### ~ hint

この ぷろぐらむには ``player`` のような なまえを つけて、しんごうきの ぷろぐらむと こんどうしないように しよう！

### ~


### ちょうせい

うごきの ちぇっくは うまく うごく？けんちの かんどを ちょうせいするために、``100`` の あたいを かえてみよう。``64`` は どうかな。

### げーむを かいりょうしよう

* あおしんごうの かん、``||music:ring tone||`` を つかって おとを ならす。
* ぱけっとの しんごうの つよさを つかって、しんごうきに ついたことを けんちする。


```package
radio
```
