# さいころ

## {はじめに @unplugged}

micro:bitででじたるの 🎲 さいころ 🎲 をつくろう！

![micro:bitの さいころ](/static/mb/projects/dice.png)

## {すてっぷ 1}

``||input:on shake||`` ぶろっくは、@boardname@ をふった 👋 ときにこーどをじっこうするよ。``||basic:Basic||`` かてごりから ``||basic:show number||`` ぶろっくをとって、``||input:on shake||`` ぶろっくのなかにいれて、すうじをひょうじしよう。

```blocks
input.onGesture(Gesture.Shake, function() {
    //@highlight
    basic.showNumber(0)
})
```

## {すてっぷ 2}

がめんのmicro:bitしみゅれーたのしろい **SHAKE** ぼたんをおすか、しみゅれーたのうえでかーそるをすばやくさゆうにうごかしてみよう。すうじの0がみえるかな？  ⭐ よくできました！ ⭐

## {すてっぷ 3}

でも、さいころにいつも0がでるのはこまるよね。``||math:Math||`` つーるぼっくすかてごりから ``||Math:pick random||`` ぶろっくをどらっぐして、``||basic:show number||`` ぶろっくの **0** のかわりにいれよう。

```blocks
input.onGesture(Gesture.Shake, function() {
    //@highlight
    basic.showNumber(randint(0, 10))
})
```

## {すてっぷ 4}

ふつうのさいころは1から6のめがでるよね。だから ``||Math:pick random||`` ぶろっくで、さいしょうのあたいを **1** に、さいだいのあたいを **6** にかえよう。

```blocks
input.onGesture(Gesture.Shake, function() {
    //@highlight
    basic.showNumber(randint(1, 6))
})
```

## {すてっぷ 5}

micro:bitしみゅれーたのしろい **SHAKE** ぼたんをもういちどおしてみよう。1から6のらんだむなすうじがみえるかな？ ⭐ よくできました！ ⭐

## {すてっぷ 6}

@boardname@ のきかいをもっていたら、こんぴゅーたにつないで ``|Download|`` ぼたんをくりっくしよう。あんないのとうりにこーどを @boardname@ におくろう。こーどがだうんろーどできたら、micro:bitにでんちぱっくをつけて、つぎのぼーどげーむででじたる 🎲 さいころとしてつかおう！

## {すてっぷ 7}
もっとすすもう - さいころをふったときにおとがでるようにおんがくぶろっくをついかしたり、micro:bitのLEDらいとですうじをあらわしたりしてみよう。micro:bitのうごきせんさーやかそくどせんさーのしくみをしりたいときは [このどうがをみよう](https://youtu.be/byngcwjO51U)。

```validation.global
# BlocksExistValidator
```

```template
input.onGesture(Gesture.Shake, function() {})
```
