# LEDつなひき

## はじめに @unplugged

``tug-of-LED`` は、にんきの **つなひきき** ろーぷげーむのかそうはんです。
ろーぷのかわりに、ちゅうおうのれつをとうしてLEDのひかりをひくことで、LEDがめんをつかいます。

![ろーぷを もった micro:bit](/static/mb/projects/tug-of-led.png)

## {すてっぷ 1}

あたらしいへんすう ``||variables:rope||`` をつくって、``||basic:on start||`` のなかにいれよう。これは
げーむのすすみぐあいをきろくします。``||variables:rope||`` へんすうは、つけるLEDの **x**
ざひょうとしてつかうので、さいしょは ``2`` にせっていします。

```blocks
let rope = 2
```

## {すてっぷ 2}

``||basic:forever||`` るーぷのなかで、``||basic:clear screen||`` をいれて、``||variables:rope||`` のいちにLEDをつけよう。

```blocks
let rope = 2
basic.forever(function() {
    basic.clearScreen();
    led.plot(rope, 2);
})
```

## {すてっぷ 3}

``||input:button A pressed||`` のいべんとをついかして、``||variables:rope||`` のあたいを **-0.1** かえよう。

```blocks
let rope = 2
input.onButtonPressed(Button.A, function () {
    rope += -0.1
})
```

## {すてっぷ 4}

``||input:button B pressed||`` のいべんとをついかして、``||variables:rope||`` のあたいを **0.1** かえよう。

```blocks
let rope = 2
input.onButtonPressed(Button.B, function () {
    rope += 0.1
})
```
## {すてっぷ 5}

ぼたんをおすとろーぷがどちらのほうこうにも **0.1** ひかれるので、``||variables:rope||`` の ``||math:round||`` のあたいをいちばんちかいLEDにつけよう。

```blocks
let rope = 2
basic.forever(function() {
    basic.clearScreen()
    led.plot(Math.round(rope), 2)
})
```

## {すてっぷ 6}

``||basic:forever||`` にもどって、``||variables:rope||`` がまいなすかどうかを ``||logic:if||`` でてすとするこーどをついかし、
そのときがめんに **A WINS** を ``||basic:show||`` しよう。

```blocks
let rope = 2
basic.forever(function() {
    basic.clearScreen();
    led.plot(Math.round(rope), 2);
    // @highlight
    if (rope < 0) {
        basic.showString("A WINS")
    }
})
```

## {すてっぷ 7}

``||logic:else if||`` じょうけんをついかして、``||variables:rope||`` が4よりおおきいかどうかを ``||logic:if||`` でてすとし、
そのときがめんに **B WINS** を ``||basic:show||`` しよう。

```blocks
let rope = 2
basic.forever(function() {
    basic.clearScreen();
    led.plot(Math.round(rope), 2);
    if (rope < 0) {
        basic.showString("A WINS")
    } else if (rope > 4) {
        // @highlight
        basic.showString("B WINS")
    }
})
```

## {すてっぷ 8}

ともだちをみつけて、ぼたんをれんだしはじめよう！
