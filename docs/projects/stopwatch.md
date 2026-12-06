# すとっぷうぉっち

## じかんが たっていく！ @unplugged

![@boardname@ すとっぷうぉっちの いらすと](/static/mb/projects/stopwatch.png)

この ぷろじぇくとは、@boardname@ を かんたんな すとっぷうぉっちに かえるよ。**A** を おすと たいまーが すたーと するよ。**B** を おすと、けいかした びょうが ひょうじ されるよ。

## {すてっぷ 1}

``||input:button A is pressed||`` の ときに こーどを うごかす いべんとを つかおう。

```blocks
input.onButtonPressed(Button.A, function () {
})
```

## {すてっぷ 2}

げんざいの ``||input:running time||`` を
へんすう ``||variables:start||`` に ほぞんする こーどを たそう。これが すたーとの じかん だよ。

```blocks
let start = 0
input.onButtonPressed(Button.A, function () {
    start = input.runningTime()
})
```

## {すてっぷ 3}

``||input:button B is pressed||`` の ときに こーどを うごかす いべんとを たそう。

```blocks
input.onButtonPressed(Button.B, function () {
})
```

## {すてっぷ 4}

``||input:running time||`` と 
``||variables:value||`` の じかんの さを けいさんする こーどを たそう。これが ぼたん Aを おしてからの けいか みりびょう だよ。

```blocks
let start = 0;
input.onButtonPressed(Button.B, function () {
    let elapsed = input.runningTime() - start;
})
```

## {すてっぷ 5}

``||variables:elapsed||`` の みりびょうの かずを ``||basic:show||`` する こーどを たそう。 
``||Math:integer division||`` を つかって ``||variables:elapsed||`` を ``1000`` で わり、びょうを もとめよう。

```blocks
let start = 0;
input.onButtonPressed(Button.B, function () {
    let elapsed = input.runningTime() - start;
    basic.showNumber(Math.idiv(elapsed, 1000))
})
```

## {すてっぷ 6}

しみゅれーたで ぷろぐらむを ためして みよう。**A** を おして すとっぷうぉっちを すたーとして、**B** を おして げんざいの けいか じかんを みよう。**B** は なんども おせるよ。

## {すてっぷ 7}

@boardname@ が つながって いれば、``|Download|`` を くりっくして こーどを おくろう！

```template
input.onButtonPressed(Button.A, function () {})
```
