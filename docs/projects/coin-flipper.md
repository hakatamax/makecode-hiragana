# こいんとす

## {はじめに @unplugged}

ほんもののこいんなげをまねる、こいんなげぷろぐらむをつくろう。あいこんのえをつかって ``heads`` か ``tails`` のけっかをあらわします。

![こいんなげの まね](/static/mb/projects/coin-flipper/coin-flipper.gif)

## {すてっぷ 1}

わーくすぺーすの ``||input:on button A pressed||`` ぶろっくからはじめよう。ここにこいんなげのこーどをいれます。

```blocks
input.onButtonPressed(Button.A, function() {
})
```

## {すてっぷ 2}

``||logic:if else||`` ぶろっくをとって、``||input:on button A pressed||`` のなかにいれよう。``||Math:pick random true or false||`` を、そのじょうけんとして ``||logic:if||`` のなかにいれよう。

``||Math:pick random true or false||`` はらんだむな ``true`` か ``false`` のあたいをかえし、それをつかってこいんなげの ``heads`` か ``tails`` のけっかをきめます。

```blocks
input.onButtonPressed(Button.A, function() {
    if (Math.randomBoolean()) {
    } else {
    }
})
```

## {すてっぷ 3}

こんどは、``||logic:if||`` と ``||logic:else||`` のりょうほうのなかに ``||basic:show icon||`` ぶろっくをいれよう。``heads`` と ``tails`` をいみするえをえらぼう。

```blocks
input.onButtonPressed(Button.A, function() {
    if (Math.randomBoolean()) {
        basic.showIcon(IconNames.Skull)
    } else {
        basic.showIcon(IconNames.Square)
    }
})
```

## {すてっぷ 4}

しみゅれーたのぼたん **A** をおして、こいんなげのこーどをためそう。

## {すてっぷ 5}

こいんなげをあにめーしょんにして、どきどきかんをくわえることができます。こいんがひっくりかえっていることをしめすために、``||logic:if||`` のまえにちがう ``||basic:show icon||`` ぶろっくをおこう。

```blocks
input.onButtonPressed(Button.A, function() {
    basic.showIcon(IconNames.Diamond)
    basic.showIcon(IconNames.SmallDiamond)
    basic.showIcon(IconNames.Diamond)
    basic.showIcon(IconNames.SmallDiamond)
    if (Math.randomBoolean()) {
        basic.showIcon(IconNames.Skull)
    } else {
        basic.showIcon(IconNames.Square)
    }
})
```

## {すてっぷ 6}

@boardname@ をもっていたら、USBにつないで ``|Download|`` をくりっくしてこーどをおくろう。

## {すてっぷ 7}

ぼたん **A** をおしてなげよう。なげがおわるまえに、うんをためして ``heads`` か ``tails`` かあててみよう！

```template
input.onButtonPressed(Button.A, function() {})
```
