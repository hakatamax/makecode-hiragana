# ろんり えくすぷろーらー

きほんのろんりえんざんこがどのようにはたらくかをみるほうほうとして、すべてのかのうなにゅうりょくちでえんざんしをてすとするぷろぐらむをつくります。

## にゅうりょくと しゅつりょく

ろんりにゅうりょくとして ``false`` と ``true`` の2つのあたいをもつ、``||variables:inputs||`` というなまえの ``||arrays:array||`` をつくろう。ろんりしきのけっかのあたいをうけとるしゅつりょくとして、もう1つのへんすう ``||variables:Q||`` をくわえよう。

```blocks
let inputs = [false, true]
let Q = false
```

## 1つの にゅうりょくの るーぷ

まず、へんすう ``||variables:A||`` のたんいつにゅうりょくてすとをつくります。ろんりえんざんこてすとのしゅつりょくは、へんすう ``||variables:Q||`` のなかにあり、LED にあいこんをひょうじします。``true`` のあたいは ``t-shirt`` をひょうじし、``false`` は ``small diamond`` をひょうじします。

1. ``||loops:for element||`` るーぷをてにいれて ``||loops:on start||`` のなかにいれよう。``||variables:index||`` へんすうのなまえを ``||variables:A||`` にかえて、``||variables:list||`` へんすうを ``||variables:inputs||`` にきりかえよう。
2. ``||variables:set Q to||`` ぶろっくを ``||loops:for element||`` るーぷのなかにひきいれて、あたいを ``||logic:false||`` にせっていしよう。
3. ``||logic:if then else||`` をみつけて、``||variables:set Q to||`` のしたにいれよう。``||variables:VARIABLES||`` つーるぼっくすのひきだしから ``||variables:Q||`` をひろって、``||logic:false||`` のうえにおとしておきかえよう。
4. ``||basic:show icon||`` を ``||logic:if then||`` のぶぶんのなかにうごかして、がぞうを ``t-shirt`` にかえよう。これが ``true`` しゅつりょくのためのがぞうだ。
5. ``||basic:show icon||`` を ``||logic:else||`` のぶぶんのなかにうごかして、がぞうを ``small diamond`` にかえよう。これが ``false`` しゅつりょくのためのがぞうだ。
6. ``||logic:if then else||`` のすぐしたに、``||loops:pause||`` と ``||basic:clear screen||`` と、もう1つの ``||basic:pause||`` ぶろっくをいれよう。かく ``||basic:pause||`` のじかんを ``500`` にせっていしよう。

```blocks
let inputs = [false, true]
let Q = false
for (let A of inputs) {
    Q = false
    if (Q) {
        basic.showIcon(IconNames.TShirt)
    } else {
        basic.showIcon(IconNames.SmallDiamond)
    }
    basic.pause(500)
    basic.clearScreen()
    basic.pause(500)
}
```

## こうとう てすと

こうとうてすとはかんたんです。しゅつりょくがにゅうりょくとおなじろんりちをもつようにするだけです。``||variables:Q||`` しゅつりょくへんすうを ``||variables:A||`` へんすうにせっていしよう。

```block
let A = false
let Q = A
```

### こうとう しんりひょう

こうとうてすとでは、にゅうりょくにたいしてこれらのしゅつりょくちがひょうじされます:

A | Q = A
-|-
**false** | ``[basic.showIcon(IconNames.SmallDiamond)]``
**true** | ``[basic.showIcon(IconNames.TShirt)]``

## NOT てすと

ひてい、つまりはんてんは、しゅつりょくがにゅうりょくとはんたいのあたいをもつようにします。つまり、しゅつりょくちはにゅうりょくとおなじでは NOT ありません。かのうなあたいは2つしかないので、しゅつりょくはにゅうりょくでは NOT もういっぽうのあたいです。

``||variables:Q||`` のしきのなかの ``||logic:false||`` を ``||logic:not||`` えんざんしでおきかえよう。``||loops:for element||`` るーぷから ``||variables:A||`` へんすうをひいてきて、``||logic:not||`` えんざんしのなかにおとそう。

```block
let A = false
let Q = !A
```

### NOT しんりひょう

NOT てすとでは、にゅうりょくにたいしてこれらのしゅつりょくちがひょうじされます:

A | ~A
-|-
**false** | ``[basic.showIcon(IconNames.TShirt)]``
**true** | ``[basic.showIcon(IconNames.SmallDiamond)]``

## 2つの にゅうりょくの るーぷ

のこりのえんざんしてすとでは、もう1つのにゅうりょくへんすうがひつようです。このへんすうは、2ばんめの ``||loops:for element||`` るーぷからきます。にゅうりょくへんすうが1つのときは、かのうなにゅうりょくちは2つだけでした。2ばんめのにゅうりょくへんすうをくわえると、にゅうりょくのくみあわせのかずは2ばいにふえます。こんどは4つのことなるにゅうりょくのかのうせいができます。そのけっか、えんざんしてすとのしんりあたいひょうは4おこになります。

もう1つの ``||loops:for element||`` るーぷをてにいれて、さいしょのるーぷのなかみすべてをかこむようにいれよう。``||variables:index||`` へんすうのなまえを ``||variables:B||`` にかえて、``||variables:list||`` へんすうを ``||variables:inputs||`` にきりかえよう。

```blocks
let inputs = [false, true]
let Q = false
for (let A of inputs) {
    for (let B of inputs) {
        Q = !A
        if (Q) {
            basic.showIcon(IconNames.TShirt)
        } else {
            basic.showIcon(IconNames.SmallDiamond)
        }
        basic.pause(500)
        basic.clearScreen()
        basic.pause(500)
    }
}
```

## OR てすと

こんどは、``||logic:or||`` えんざんしをてにいれて、``||variables:Q||`` のしきのなかの ``||logic:not||`` とおきかえよう。そとがわの ``||loops:for element||`` るーぷから ``||variables:A||`` へんすうをひいてきて、``||logic:or||`` えんざんしのひだりがわにおとそう。うちがわの ``||loops:for element||`` るーぷから ``||variables:B||`` へんすうをひきくだろして、``||logic:or||`` えんざんしのみぎがわにおとそう。

```block
let A = false
let B = false
let Q = A || B
```
### OR しんりひょう

OR てすとでは、にゅうりょくにたいしてこれらのしゅつりょくちがひょうじされます:

A | B | A + B
-|-|-
**false** | **false** |  ``[basic.showIcon(IconNames.SmallDiamond)]``
**false** | **true** |  ``[basic.showIcon(IconNames.TShirt)]``
**true** | **false** |  ``[basic.showIcon(IconNames.TShirt)]``
**true** | **true** |  ``[basic.showIcon(IconNames.TShirt)]``

## AND てすと

こんどは、``||variables:Q||`` のしきのなかの ``||logic:or||`` えんざんしのしゅるいを ``||logic:and||`` えんざんしのしゅるいにきりかえよう:

```block
let A = false
let B = false
let Q = A && B
```

### AND しんりひょう

AND てすとでは、にゅうりょくにたいしてこれらのしゅつりょくちがひょうじされます:

A | B | A · B
-|-|-
**false** | **false** |  ``[basic.showIcon(IconNames.SmallDiamond)]``
**false** | **true** |  ``[basic.showIcon(IconNames.SmallDiamond)]``
**true** | **false** |  ``[basic.showIcon(IconNames.SmallDiamond)]``
**true** | **true** |  ``[basic.showIcon(IconNames.TShirt)]``

## XOR てすと

XOR をてすとするために、[ぶーるようそ](/courses/logic-lab/elements#xor) の XOR しきをつかいます。``||logic:LOGIC||`` ぶろっくをどらっぐしてはいちし、``||variables:Q||`` のしきがつぎのようにみえるようにしよう:

```block
let A = false
let B = false
let Q = (A || B) && !(A && B)
```
### XOR しんりひょう

XOR てすとでは、にゅうりょくにたいしてこれらのしゅつりょくちがひょうじされます:

A | B | A ⊕ B
-|-|-
**false** | **false** |  ``[basic.showIcon(IconNames.SmallDiamond)]``
**false** | **true** |  ``[basic.showIcon(IconNames.TShirt)]``
**true** | **false** |  ``[basic.showIcon(IconNames.TShirt)]``
**true** | **true** |  ``[basic.showIcon(IconNames.SmallDiamond)]``
<br/>

## ~button /courses/logic-lab/logic-gates

つぎ: ろんりげーと

## ~