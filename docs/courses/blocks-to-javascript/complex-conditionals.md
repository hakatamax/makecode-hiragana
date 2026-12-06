# ふくざつなじょうけんぶんき

## ふくすうの じょうけん

2ついじょうのじょうけんがしんであるばあいにじっこうしたいこーどがあることがあります。``||logic:if then||`` ぶろっくでは、``||logic:and||`` ぶろっくと ``||logic:or||`` ぶろっくでじょうけんをくみあわせられます。たとえば、らんすうが `0` から `9` のまにあるかみたいばあい、2つのじょうけんを ``||logic:if then||`` にいれて、``||logic:and||`` でつなげられます。

```blocks
let rando = randint(-20, 20)
if (rando >= 0 && rando < 10) {
    basic.showNumber(rando)
}
```

これは、けっかがあたいのはんいないにあるかどうかをちぇっくするほうほうです。このばあいは `0` から `9` です。`15` から `18` のまのあたいもふくめたいばあいはどうでしょう？もう1つのはんいちぇっくをついかして、``||logic:or||`` でつなげるだけです。

```blocks
let rando = randint(-20, 20)
if ((rando >= 0 && rando < 10) || (rando >= 15 && rando < 18)) {
    basic.showNumber(rando)
}
```

これらすべてのじょうけんを1つの ``||logic:if then||`` にいれると、おおきくてふくざつなぶろっくになります。かんぜんなじょうけんぶんがりょうほうのはんいちぇっくをどのようにおこなうかみにくくなります。ときには、JavaScriptえでぃたでこーどをよむほうが、じょうけんのじゅんじょやつながりがみやすくなります。

```typescript
let rando = randint(-20, 20)
if ((rando >= 0 && rando < 10) || (rando >= 15 && rando < 18)) {
    basic.showNumber(rando)
}
```

みてのとうり、このじょうけんのこーどをよむことは、JavaScriptのほうがかんたんにおもえるかもしれません。

## いれこの `if` ぶん

1つの ``||logic:if then||`` ぶろっくがべつのぶろっくのなかにおかれたばあい、らんすうをちぇっくするためのかくじょうけんは、それぞれじぶんの ``||logic:if then||`` のなかにいれられます。これにより、まえに2つのじょうけんを ``||logic:if then||`` にいれたばあいとおなじけっかがえられます。

```block
let rando = randint(-20, 20)
if (rando >= 0) {
    if (rando < 10) {
        basic.showNumber(rando)
    }
}
```

えでぃたをJavaScriptひょうじにきりかえると、2つめの ``if ()`` ぶんがじさげされていて、1つめの `{ }` のなかにはいっていることがわかります。これは、1つめのなかにおさまる2つめの ``||logic:if then||`` ぶろっくといっちします。これらは _いれこの_ ifぶんとよばれます。

```typescript
let rando = randint(-20, 20)
if (rando >= 0) {
    if (rando < 10) {
        basic.showNumber(rando)
    }
}
```

## へいれつの `if` じょうけん

1つのじょうけんかべつのじょうけんがしんであるかをちぇっくしたいばあい、それらを ``||logic:or||`` ぶろっくでつなげられます。れいとして、ぼたん **A** か **B** のどちらかがおされたときに、せいほうけいのあいこんをひょうじしましょう。

```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A) || input.buttonIsPressed(Button.B)) {
        basic.showIcon(IconNames.Square)
    } else {
        basic.showIcon(IconNames.No)
    }
})
```

2つの ``||input:button is pressed||`` ぶろっくは、``||logic:if then||`` じょうけんぶんのなかで ``||logic:or||`` でつながっていて、2つのぼたんのうちの1つがいまおされているかどうかをちぇっくします。

JavaScriptえでぃたの ``if`` ぶんのなかのじょうけんをみると、2つのじょうけんがOR（``||``）えんざんしでつながっていて、どちらかのぼたんがおされればじょうけんが `true` になることがわかります。つまり、じょうけんは _へいれつに_ どうさします。

```typescript-ignore
if (input.buttonIsPressed(Button.A) || input.buttonIsPressed(Button.B)) {
    basic.showIcon(IconNames.Square)
}
```

うえのこーどとおなじじょうけんちぇっくを、ことなるかたちでつくることができます。こーどをすこしへんこうして、``||logic:else if||`` をそうにゅうし、ぼたんおしのじょうけんの1つをそのなかにいれられます。このばーじょんはまえのようにどちらかのぼたんおしをちぇっくしますが、もう1つの ``||basic:show icon||`` がひつようで、こーどがふえます。


```blocks
basic.forever(function () {
    if (input.buttonIsPressed(Button.A)) {
        basic.showIcon(IconNames.Square)
    } else if (input.buttonIsPressed(Button.B)) {
        basic.showIcon(IconNames.Square)
    } else {
        basic.showIcon(IconNames.No)
    }
})
```

## じょうけんしき

おおくのばあい、じょうけんてすとのけっかをおぼえておくために、しんぎちのへんすうをせっとするひつようがあります。おんどが `10` どみまんのときに `true` になるしんぎちのへんすう ``cold`` をせっとしたいばあい、``||logic:if then else||`` ぶろっくをつかっておこなえます。

```block
let cold = false
if (input.temperature() < 10) {
    cold = true
} else {
    cold = false
}
```

これをもっとちょくせつてきにおこなうほうほうは、しんぎちのへんすうに _じょうけんしき_ のけっかをせっとすることです。これは、ふつう ``||logic:if then||`` ぶろっくのなかにいれるじょうけんをとりだして、そのまましんぎちのへんすうにだいにゅうすることでおこないます。

```block
let cold = input.temperature() < 10
```

JavaScriptえでぃたでは、このぶろっくはつぎのようなかんたんなへんすうへのだいにゅうとしてひょうじされます:

```typescript-ignore
let cold = input.temperature() < 10
```

じょうけんしきは、ほかのかたのへんすうをせっていするためにもつかえます。まえのれいの ``||logic:if then else||`` ぶろっくをつかいますが、こんどは、あたたかいときやさむいときにいうめっせーじのもじれつをせっていしましょう。

```blocks
let heatMessage = ""
if (input.temperature() < 10) {
    heatMessage = "COLD"
} else {
    heatMessage = "WARM"
}
```

こんどは、``||logic:if then else||`` ぶろっくのじょうけんをつかって、もじれつへんすう ``heatMessage`` をちょくせつせっとしましょう。そのために、JavaScriptえでぃたにきりかえるひつようがあります。じょうけんしきのけっかをつかってへんすうのあたいをせっとするかわりに、しきが ``heatMessage`` のあたいのせんたくしをきめます。

しきのけっかにもとづいてへんすうをせっとするために、あたいのせんたくしは、しきのちょくごに `?` をつかっておかれます。`true` のけっかのあたいのせんたくしがさいしょにのべられ、つぎに `:` がつづき、そののちに `false` のけっかのあたいのせんたくしがつづきます。つぎのようになります:

```typescript
let heatMessage = input.temperature() < 10 ? "COLD" : "WARM"
```

``heatMessage`` へんすうは、おんどがせっし `10` どみまんのばあいは ``"COLD"`` というもじれつに、おんどが `10` どいじょうのばあいは ``"WARM"`` にせっとされます。
