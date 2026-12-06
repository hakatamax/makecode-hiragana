# プロジェクト: ボードゲーム

![げーむの こまの くろーずあっぷ](/static/courses/csintro/conditionals/game-pieces.jpg)

## はじめに

おおくのぼーどげーむは、うごきをしらせたり、ひんとをていきょうしたりするためにでんしおもちゃをつかいます。「electronic board game」でけんさくすると、おんらいんにおもしろいれいがいくつかあります。れいはこちらです:

[Dark Tower](https://youtu.be/cxrY7MWEkwE) (Orson Welles しゅつえん): これは、こまがはじからはじまってちゅうおうにむかってすすむえんけいのぼーどげーむのれいです。

[Stop Thief Electronic Board Game のこまーしゃる 1979](https://www.youtube.com/watch?v=q3wpPRdDy4E): このぼーどげーむは、げーむぼーどでなにをすべきかをみつけるのにやくたつおんせいのひんとをあたえるでばいすをつかいます。おとをひんととしてつかうほうほうのよいれいです。

## 課題

micro:bit がちゅうしんてきなきのうであるおりじなるのぼーどげーむぷろじぇくとをさくせいしよう。ぼーどげーむのるーるはじょうけんぶんをつかうべきです。

つぎのものをかんがえだそう:

* かかれたるーるのせっと (あそびほう)
* げーむぼーど
* micro:bit ようのぷろぐらむ
* micro:bit もふくめた、げーむのさまざまなこま、かーど、そのほかのようそのうつしんどきゅめんとと、micro:bit こーどのすくりーんしょっと。かくうつしんには、そのうつしんがなにをきろくしているかをせつめいするきゃぷしょんをつけるべきです。
* ふりかえり: あいであのぶれいんすとーみんぐから、こうちく、ぷろぐらみんぐ、べーたてすとまでのげーむつくりのぷろせすをせつめいするてきすとえんとり。

micro:bit はげーむぼーどやげーむのこまとれんけいしてきのうするひつようがあり、げーむのちゅうしんてきなきのうであるべきです。りそうてきには、たんなる6めんだいすのだいたいいじょうのものであるべきです。

micro:bit はつぎのことをするかもしれません:

* 2つのこまのまのたたかいのけっかをしみゅれーとする
* らんだむにことなるいどうほうこうをさす
* げんざいのかたむきにもとづいてけっかをせいせいする
* らんだむにぷれいやーをさしてだつらくさせる
* どうてきなすこあをひょうじする
* ...そうぞうりょくをじゆうにはたらかせよう!

micro:bit におりじなるななにかをさせるこーどをかいてみよう。れいはこちらです:

![げーむの こまの くろーずあっぷ](/static/courses/csintro/conditionals/battle-pieces.jpg)

### バトルの駒

このれいでは、こまはさいだいのつよさからはじまり、ぼーどうえのらんだむないべんとにもとづいてぽいんとをうしないます。

るーる: 2つのこまがおなじますでであうと、たたかいます。

* A をおしてこま A のつよさをにゅうりょくする。
* つぎに B をおしてこま B のつよさをにゅうりょくする。
* micro:bit をふってたたかいのしょうしゃをけっていする。しょうしゃはかくこまのつよさにひれいしてらんだむです。

```blocks
let p2 = 0
let p1 = 0
input.onButtonPressed(Button.A, () => {
    p1 += 1
    basic.showNumber(p1)
})
input.onButtonPressed(Button.B, () => {
    p2 += 1
    basic.showNumber(p2)
})
input.onGesture(Gesture.Shake, () => {
    if (randint(0, p1 + p2) <= p1) {
        basic.showString("A")
    } else {
        basic.showString("B")
    }
})
```

かいけつりんく: [Battle Pieces ぷろじぇくと](https://makecode.microbit.org/_0fx9hY9EbM5T)

### ~ hint

#### ボーナス

micro:bit はかそくどせんさーをつかって、ふっているときをけんしゅつします。かそくどせんさーはじっさいにどのようにきのうするのでしょうか?

https://www.youtube.com/watch?v=byngcwjO51U

### ~

### スペースレース

かちほう: ちきゅうからはじめて、もくひょうはかせいにすすむことです。さいしょにかせいにとうたつしたにんがしょうしゃです。

るーる:

* micro:bit をふって、どれだけすすめるかをらんだむにする。
* ぴんくのますにとまったら、まえのろーるのかずがでるまで micro:bit の B をおそう。つぎに A と B をどうじにおして、ますのかずにもとづいてうごくかどうかをみよう。
* さいだい4にんのぷれいやー。

![すぺーす れーす げーむ](/static/courses/csintro/conditionals/space-race.jpg)
_Finished game_

![micro:bit ほるだー しかく](/static/courses/csintro/conditionals/microbit-holder.jpg)
_micro:bit holder_

![げーむの こま](/static/courses/csintro/conditionals/game-pieces.jpg)
_Game pieces_

```blocks
let yes_or_no = 0
let current_roll = 0
let previous_roll = 0
input.onButtonPressed(Button.AB, () => {
    previous_roll = 0
    if (4 <= previous_roll) {
        yes_or_no = randint(0, 8)
    }
    if (4 > previous_roll) {
        yes_or_no = randint(0, 5)
    }
    if (2 < yes_or_no) {
        basic.showString("YES")
        basic.clearScreen()
    } else {
        basic.showString("NO")
        basic.clearScreen()
    }
})
input.onGesture(Gesture.Shake, () => {
    current_roll = randint(0, 6)
    basic.showNumber(current_roll + 1)
    basic.pause(5000)
    basic.clearScreen()
})
input.onButtonPressed(Button.B, () => {
    previous_roll += 1
    basic.showNumber(previous_roll)
})
input.onButtonPressed(Button.A, () => {
    previous_roll += -1
    basic.showNumber(previous_roll)
})
basic.showString("SPACE RACE")
previous_roll = 0
```

かいけつりんく: [Space Race ぷろじぇくと](https://makecode.microbit.org/_H7kPewAyifhk)

## ジャーナルのテーマ

じゃーなるにみじかいふりかえり (やく150〜300ご) をかき、つぎのてんにこたえよう:

* とくていのぼーどげーむのあいであをどのようにきめたかせつめいしよう。
* このげーむをつくるかていでおどろいたことはなんでしたか?
* このげーむのせっけいかていでこんなんだったてんをせつめいし、どのようにかいけつしたかをせつめいしよう。
* ほかのにんにげーむをあそんでもらったばあい、どんなふぃーどばっくをもらいましたか? それはげーむのかいぜんにどのようにやくたちましたか? げーむるーるのいちぶとしてつかったじょうけんぶんはなんでしたか?
* MakeCode ぷろぐらむをこうかいし、りんくをふくめよう。
