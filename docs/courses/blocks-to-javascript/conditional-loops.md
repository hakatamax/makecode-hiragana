# じょうけんるーぷ

## ~ avatar

JavaScriptでじょうけんつきるーぷぶろっくをあつかい、もっといろいろできるようにしよう。

## ~

じょうけんつきるーぷでは、じょうけんがしんであるかん、ぷろぐらむのいちぶをふくすうかいじっこうできます。MakeCodeでは、これらのじょうけんつきるーぷは **[while](/blocks/loops/while)**、**[for](/blocks/loops/for)**、**[repeat](/blocks/loops/repeat)** のぶろっくにあります:

```block
while (true) {}
```

```block
for (let index = 0; index <= 4; index++) {}
```

```block
for (let i = 0; i < 4; i++) {}
```

JavaScriptでは、るーぷのなかのこーどは、るーぷぶんと、そのじょうけん、そしてなかかっこ `{ }` でかこまれています。じょうけんは、るーぷがつづくかとまるかをしめし、るーぷぶんのすぐとなりのまるかっこ ``( )`` のなかにあります。えでぃたにいって、うえにしめした3つのぶろっくをとりだして、JavaScriptにきりかえよう。こめんとをのぞいたそのこーどは、ちょうどつぎのようになっているはずです:

```typescript
// the 'while' loop of course
while (true) {
    // repeated code right here
}

// the for loop is here
for (let index = 0; index <= 4; index++) {
    // repeated code right here
}

// this is a 'repeat' loop, really!
for (let i = 0; i < 4; i++) {
    // repeated code right here
}
```

よそうしていなかったかもしれないことの1つは、``||loops:repeat||`` ぶろっくは、じっさいにはJavaScriptでは ``for () { }`` るーぷだということです。これについてはあとですこしはなします。

## while るーぷ

``||loops:while||`` るーぷは、おそらくもっともたんじゅんなるーぷです。じょうけんは1つだけで、それがしんであるかん、なかのこーどがうごきつづけます。ここのるーぷは、``count`` が `5` のあたいにたっするまで、``count`` へんすうのすうちをがめんにひょうじします。


```block
let count = 0
while (count < 5) {
    basic.showNumber(count)
    count += 1
    basic.pause(500)
}
```

JavaScriptでは、るーぷのなかのこーどは **while** るーぷと、そのじょうけん、なかかっこ `{ }` でかこまれています。じょうけんは、**while** ぶんのすぐとなりのまるかっこのなかにあります。このこーどをJavaScriptえでぃたにこぴーしよう:

```typescript
let count = 0
while (count < 5) {
    basic.showNumber(count)
    count += 1
    basic.pause(500)
}
```

しみゅれーたでみて、``count`` のあたいが `0` から `4` にどうかわるかかくにんしよう。

では、るーぷのさいしょから ``while (count < 5)`` をとりだして、るーぷのおわりの、るーぷをとじる `}` とおなじおこにおこう。るーぷはつぎのようになるはずです:

```typescript-ignore
let count = 0
 {
    basic.showNumber(count)
    count += 1
    basic.pause(500)
} while (count < 5)
```

``} while (count < 5)`` のあるおこのさいごになみせんがひょうじされます。これは、こーどがむこうであることをいみします。しんぱいしないで、いますぐなおしましょう！るーぷのさいしょで、さちゅうかっこ `{` のちょくぜんに ``do`` というたんごをそうにゅうしよう。えらーがきえて、しみゅれーたは、るーぷのさいしょに ``while`` というたんごがあったときとおなじように、`0` から `4` までかぞえるはずです。

```typescript
let count = 0
do {
    basic.showNumber(count)
    count += 1
    basic.pause(500)
} while (count < 5)
```

いまいったことは、**do** るーぷ、またはときには **do while** るーぷとよばれるものをつくったことです。これは、そとがわがうらかえしになった **while** るーぷです。つうじょうの **while** とおなじようにどうさしますが、るーぷのじょうけんはさいごまでちぇっくされません。るーぷのなかのこーどがさいしょにじっこうされるとき、るーぷのじょうけんが、なかのこーどをじっこうするのにじゅうぶんであることをぜんていとしています。しかし、``count`` のあたいが、るーぷのまえに ``let count = 5`` のようなむこうなあたいでしょきかされていたばあい、なかのこーどは、のぞまないあたいでもじっこうされてしまいます。**do** るーぷはあまりつかわれませんが、ばあいによってはべんりです。

## for るーぷ

``||loops:for||`` るーぷぶろっくは、いんでっくすのあたいと、るーぷをやめるじょうけんのりょうほうをあたえてくれるので、とてもべんりです。いんでっくすのあたいにより、れんぞくしたあたいを1つずつ _くりかえしすすめる_ ことができます。るーぷのじょうけんには、いんでっくすのあたいをちぇっくのいちぶとしてふくめることができます。たとえば、つかいたいさいごのあたいにたっしたときなどです。`0` から `4` までかぞえるれいでは、いんでっくすをそのままかうんととしてつかえます。ぶろっくえでぃたで、このれいのぶろっくをとりだそう:

```block
for (let index = 0; index <= 4; index++) {
    basic.showNumber(index)
    basic.pause(500)
}
```

くりかえしのほうこうをかえて、いんでっくすをふのほうこうにくりかえす（げんしょうするいんでっくす）ことで、`4` から `0` のあたいをひょうじしたいばあいはどうでしょう？JavaScriptえでぃたにきりかえて、このへんこうをしましょう。**for** ぶんのぎょうで、``index = 0`` を ``index = 4`` にへんこうしよう。つぎに、じょうけんを ``index <= 4`` から ``index >= 0`` にへんこうしよう。さいごに、いてれーた ``index++`` を ``index--`` にへんこうしよう。


```typescript
for (let index = 4; index >= 0; index--) {
    basic.showNumber(index)
    basic.pause(500)
}
```

しみゅれーたでは、がめんにひょうじされるあたいが `4` から `0` へかうんとだうんするのがみえるようになりました。このかたちの **for** るーぷはぶろっくにはふくざつすぎるので、ぶろっくえでぃたにきりかえると、るーぷぜんたいがはいいろのぶろっくにひょうじされます。

```block-ignore
for (let index = 4; index >= 0; index--) {
    basic.showNumber(index)
    basic.pause(500)
}
```

### for るーぷの じょうけん

**for** るーぷぶんのじょうけんは、るーぷのいんでっくすをつかうひつようはありません。のぞむなら、ほかのじょうけんのあたいをつかうこともできます。さいしょのれいをふくげんして、``||input:on button A pressed||`` をとりこもう。``showNumbers`` というへんすうをつくって、`true` にせっとしよう。``||input:on button A pressed||`` のなかで、``showNumbers`` を ``false`` にせっとしよう。

```blocks
let showNumbers = true
input.onButtonPressed(Button.A, function () {
    showNumbers = false
})
for (let index = 0; index <= 4; index++) {
    basic.showNumber(index)
    basic.pause(500)
}
```

ぼたんをおすと ``showNumbers`` が `true` にかわりますが、るーぷにはなにもしません。JavaScriptにきりかえて、**for** るーぷのじょうけんを ``index <= 4`` から ``showNumbers`` だけにへんこうしよう。これは ``showNumbers == true`` のちぇっくとおなじですが、よりみじかいかきかたです。

```typescript
let showNumbers = true
input.onButtonPressed(Button.A, function () {
    showNumbers = false
})
for (let index = 0; showNumbers; index++) {
    basic.showNumber(index)
    basic.pause(500)
}
```

じょうけんをいんでっくすをつかうことからへんこうしたので、ぼたん **A** をおすまで、るーぷはえいえんにかぞえつづけます。

## くりかえしるーぷ

そう、まえにみたように、``||loops:repeat||`` るーぷぶろっくは、じつは **for** るーぷであることがわかります。ほんとうです。ただし、このかたちの **for** るーぷは、るーぷのなかのこーどをたんにくりかえすためにつかわれます。なかみのこーどは、**for** るーぷぶんでつかわれるいんでっくすのあたいではなにもしません。

```block
let count = 0
for (let index = 0; index < 5; index++) {
    basic.showNumber(count)
    count += 1
    basic.pause(500)
}
```

``||loops:repeat||`` ぶろっくのこーどをすこしだけへんこうしましょう。``||loops:repeat||`` るーぷのぶろっくと、`0` から `4` までかぞえてひょうじするためのなかのぶろっくをとりだそう。JavaScriptにきりかえよう。

```typescript
let count = 0
for (let index = 0; index < 5; index++) {
    basic.showNumber(count)
    count += 1
    basic.pause(500)
}
```

``index`` のいんでっくすのあたいを、``basic.showNumber()`` のなかの ``count`` にくわえよう。また、``count += `` のぎょうさくじょしよう。こーどはつぎのようになるはずです:

```typescript
let count = 0
for (let index = 0; index < 5; index++) {
    basic.showNumber(count + index)
    basic.pause(500)
}
```

しみゅれーたでじっこうすると、このこーどはまえとおなじようにどうさしますが、こんどはがめんにひょうじされるあたいが、``count`` じたいのあたいではなく、るーぷのいんでっくすでふえていきます。では、ぶろっくにもどして、どのようにみえるかかくにんしよう:

```block
let count = 0
for (let index = 0; index < 5; index++) {
    basic.showNumber(count + index)
    basic.pause(500)
}
```

あれ！もとの ``||loops:repeat||`` るーぷが ``||loops:for||`` るーぷにかわりました！なぜでしょう？それは、るーぷのなかのこーどが、るーぷぶんのいんでっくすをつかったためです。これによりるーぷはよりふくざつになり、たんになかみをくりかえすだけではなくなります。
