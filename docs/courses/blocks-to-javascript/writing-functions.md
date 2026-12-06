# かんすうをかこう

## ~ avatar

さいりようしたいこーどをたもつためにかんすうをつくろう。JavaScriptでかくと、とてもべんりなかんすうがつくれます。

## ~

おおくのばあい、にたたすくをふくすうかいおこなうために、こーどのいちぶをつかいたくなります。ぷろぐらむのふくすうのばしょにそのこーどをおくかわりに、かんすうのなかにおいてさいりようできます！

## かんすう

がめんになまえをひょうじするこーどがあるかもしれません:

```blocks
basic.showString("My name is: ")
basic.pause(300)
basic.showString("Super Coder")
```

ぷろぐらむのふくすうのばしょからなまえをひょうじしたいばあいは、それぞれのばしょでこの3つのぶろっくをくりかえすひつようがあります。このれいでは、おなじ3つのこーどのぶろっくを2かいつかって、なまえを2かいひょうしめしています:

```blocks
// Countdown to show my name
let count = 10
while (count > 0) {
    basic.showNumber(count)
    count -= 1
}
// show my name now...
basic.showString("My name is: ")
basic.pause(300)
basic.showString("Super Coder")// wait 2 seconds and show my name again
basic.pause(2000)
// show my name again...
basic.showString("My name is: ")
basic.pause(300)
basic.showString("Super Coder")
```

かんすうをつかえば、なまえをひょうじするためのすべてのこーどを1かところにおいて、それを _よびだす_ ことでさいりようできます。ためしてみましょう！

ぶろっくえでぃたで、つーるぼっくすにいって **じょうきゅうしゃむけ** をくりっくしよう。ぶろっくかてごりがもっとひょうじされ、その1つが ``||functions:Functions||`` です。``||functions:Functions||`` をくりっくして、**Make a Function** ぼたんをおそう。かんすうに ``"showMyName"`` となまえをつけて、**OK** をくりっくしよう。なまえをひょうじするためにつかう3つのぶろっくをついかしよう。``||functions:Functions||`` にもどって、``||functions:call function showMyName||`` をとりだして、``||basic:on start||`` のなかにいれよう。

```blocks
function showMyName() {
    basic.showString("My name is: ")
    basic.pause(300)
    basic.showString("Super Coder")
}

showMyName()
```

これで、なまえをひょうじするかんすうができ、そのなかのこーどは、なまえをつかってかんすうがよびだされたときにじっこうされます。JavaScriptえでぃたにきりかえて、かんすうのこーどをみよう:

```typescript
function showMyName() {
    basic.showString("My name is: ")
    basic.pause(300)
    basic.showString("Super Coder")
}

showMyName()
```

JavaScriptでは、かんすうは ``function`` ぶんをつかい、**showMyName** のようななまえをもち、なまえをひょうじするためのこーどはなかかっこ `{` と `}` のなかにあります。かんすうのなか、かっこのまにいれられたこーどは、かんすうの _ほんたい_ とよばれます。かんすうをつかうには、それを _よびだします_ 。これは、ぷろぐらむのどこかでかんすうのなまえをつかって、じっさいにそのなかのこーどをじっこうすることをいみします。

ここでは、なまえを2かいひょうしめするぷろぐらむは、おなじ3つのひょうじこーどのぶろっくをくりかえすかわりに、**showMyName** かんすうをつかっています:

```blocks
// A function to show my name
function showMyName() {
    basic.showString("My name is: ")
    basic.pause(300)
    basic.showString("Super Coder")
}

// Countdown to show my name
let count = 10
while (count > 0) {
    basic.showNumber(count)
    count -= 1
}
// show my name now...
showMyName()
// wait 2 seconds and show my name again
basic.pause(2000)
// show my name again...
showMyName()
```

かんすう **showMyName** を2かいつかった（よびだした）ことがわかります。そして、なまえをひょうじするためにそれらのぶろっくをふたたびつかうひつようはありませんでした。

## かんすうの ぱらめーた

かんすうは、とくにたくさんのこーどのばあい、こーどをさいりようしたいときにほんとうにべんりだということがわかります！でもまってください、かんすうは、さぎょうするためのじょうほうをおくることができると、さらにきょうりょくになります！

**showMyName** かんすうは、だれのなまえでもひょうじできればほんとうにすばらしいものになります。では、どうすればそれができるでしょうか？ _ひきすう_ をつかいましょう。ひきすうはへんすうのようなものですが、かんすうのためだけのとくべつなへんすうです。ぷろぐらむがかんすうにあたいをおくる、つまり _わたす_ ことをかのうにします。へんすうとおなじように、ひきすうには、わたされるあたいの [かた](/types) があります。かんすうでひきすうをつかうには、JavaScriptえでぃたでそのこーどをあつかうひつようがあります。ひきすうをつかうと、かんすうはぶろっくにするにはふくざつすぎるためです。

JavaScriptえでぃたにいって、かんすうのなまえを **showMyName** から **showName** だけにへんこうしよう。かんすうのなまえのうしろの `(` `)` のまに ``name: string`` をそうにゅうして、だれのなまえでもひょうじできるひきすうをあたえよう。

```typescript
// A function to show anyone's name
function showName(name: string) {
    basic.showString("My name is: ")
    basic.pause(300)
    basic.showString(name)
}
```

**showName** のひきすうのなまえは、もちろん ``name`` です。ひきすうは [もじれつ](/types/string) かたなので、だれのなまえのてきすとでもいれることができます。かんすうはこのあたらしいなまえでつかわれ、つまりよびだされ、だれかのなまえのてきすとはかんすうのかっこ `(` と `)` のなかでわたされます。

かんすうのなかでは、ひきすうは ``basic.showString(name)`` といっしょにつかわれます。ひきすうのてきすとあたいががめんにひょうじされます。これは、いぜんのようにだれかのなまえのじっさいの、つまり _りてらるな_ てきすとではありません。これが、なまえがかんすうに _わたされ_ 、かんすうで _つかわれる_ ほうほうです。かんすうがあたらしいちからをえたので、つかってみましょう！ここにしめしたついかのおこなをくわえよう:

```typescript
// my friend's name
let friendName = "Ace Debugger"

// A function to show anyone's name
function showName(name: string) {
    basic.showString("My name is: ")
    basic.pause(300)
    basic.showString(name)
}

// show my name...
showName("Super Coder")
// wait 2 seconds and show my friend's name
basic.pause(2000)
// show my friend's name...
showName(friendName)
```

まえのように、かんすうを2かいつかいましたが、こんどはなまえをかんすうにおくっています。**showName** のさいしょのよびだしは、``name`` ひきすうのあたいとしてりてらるなてきすともじれつ `"Super Coder"` をつかっています。ひきすうはもじれつなので、べつのもじれつへんすうのあたいをかんすうにおくることもできます。これは、``friendName`` が **showName** にわたされるときにおこなわれます。

おぼえておこう: かんすうはいまやひきすうをつかっているので、ぶろっくにへんかんするにはふくざつすぎます。そのため、**ぶろっく** ひょうじにきりかえると、そのかんすうははいいろのぶろっくとしてひょうじされます。

```blocks
// A function to show anyone's name
function showName(name: string) {
    basic.showString("My name is: ")
    basic.pause(300)
    basic.showString(name)
}

// show my name...
showName("Super Coder")
```

## もどりち

もうかんすうはこれいじょうすばらしくなれないとおもっているでしょう？ところが、もっとよくなります。かんすうは、しごとをおえたのちにあたいをかえすことができます。すごいでしょう？これは _もどりち_ とよばれ、かんすうがいったしごとやけいさんのけっかです。すべてのかんすうにもどりちがあるわけでも、ひつようなわけでもありません。なまえをひょうじするかんすうは、がめんにひょうじしただけです。ぷろぐらむにけっかをかえすひつようはありませんでした。しかし、でーたをつかってさぎょうし、けっかをていきょうするかんすうをつくることもできます。

れいとして、`1` から `100` までのすうちのごうけいをしりたいとします。これはるーぷでけいさんできます:

```blocks
let sum = 0
for (let i = 0; i <= 100 - 1; i++) {
    sum += i + 1
}
basic.showNumber(sum)
```

これをおこなうもっとよいほうほうは、すうちをごうけいするかんすうをつくることです。さいだいのかずをひきすうとしてわたせるようにすれば、`100` だけにかぎらなくなります。JavaScriptえでぃたでは、つぎのようなかんすうをつくれます:

```typescript
function seriesSum(n: number) {
    let sum = 0;
    for (let i = 1; i <= n; i++) {
        sum += i
    }
    basic.showNumber(sum)
}

seriesSum(100)
basic.pause(2000)
seriesSum(25)
```

きゅうすうのごうけいをひょうじしたくないけれど、そのあたいをほかのばしょでつかいたいばあいはどうでしょう？かんすうにもどりちをついかすることで、そのかずがえられます。

```typescript
function seriesSum(n: number) {
    let sum = 0;
    for (let i = 1; i <= n; i++) {
        sum += i
    }
    return sum
}
```

これは、かえすあたいといっしょに ``return`` ぶんをつかっておこないます。もどりちは、`1` のようなりてらるあたいでも、``sum`` のようなへんすうでもかまいません。これで、**seriesSum** からのもどりちを、ぷろぐらむのほかのぶぶんでつかえるようになりました。

```typescript
let total = 0

function seriesSum(n: number) {
    let sum = 0;
    for (let i = 1; i <= n; i++) {
        sum += i
    }
    return sum
}

total = seriesSum(100)
basic.showNumber(total)
```

かんすうをいろいろなほうほうでなんかいもつかいましょう。このこーどをJavaScriptえでぃたにこぴーして、**seriesSum** のいろいろなつかいかたであたいががめんにひょうじされるのをみよう。

```typescript
let total = 0

function seriesSum(n: number) {
    let sum = 0;
    for (let i = 1; i <= n; i++) {
        sum += i
    }
    return sum
}

// add ten to the sum
total = seriesSum(100) + 10
basic.showNumber(total)
basic.pause(2000)
// add two sums together
total = seriesSum(100) + seriesSum(25)
basic.showNumber(total)
basic.pause(2000)
// use the sum of the last series as the maximum
total = seriesSum(total)
basic.showNumber(total)
basic.pause(2000)
// use the return code of the function as a parameter
basic.showNumber(seriesSum(100))
```

かんすうはほんとうにべんりで、できることやつかいかたのはばがひろいというかんがえがつかめてきました！

## かんすうと こーどの へんこう

かんすうをつかうほんとうのりてんの1つは、こーどをへんこうするさいの _ふくさよう_ をせいげんすることです。**seriesSum** かんすうのなかのこーどは、1かいのえんざんでごうけいをけいさんするかんたんなすうしきにおきかえられることにきづくかもしれません。``for`` るーぷぜんたいをおきかえて、かんすうのほんたいをほんとうにかんたんにできます:

```typescript
function seriesSum(n: number) {
    return (n * (n + 1)) / 2
}
```

ぷろぐらむがきゅうすうのごうけいをけいさんするためにかんすうをつかっていなくて、このへんこうをしたいばあい、ぷろぐらむのなかの、この `for` るーぷがあるすべてのばしょをみつけるひつようがあります。それにより、さぎょうりょうも、こーどにまちがいがはいりこむかのうせいもおおきくふえます。かんすうをつかうことで、こーどのへんこうは1かところだけですみ、ぷろぐらむののこりのぶぶんはへんこうするひつようがありません。これにより、あたらしいえらーやおかしなどうさがおこりうるばしょをげんていできます。
