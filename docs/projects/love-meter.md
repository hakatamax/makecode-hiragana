# らぶめーたー

## {はじめに @unplugged}

きょうはどれくらいあい 😍 をだしているかな？ micro:bitで 💓 らぶめーたー 💓 のきかいをつくろう！

![Love meter banner message](/static/mb/projects/love-meter/love-meter.gif)

## {すてっぷ 1}

この ``||input:on pin pressed||`` ぶろっくをつかって、micro:bitのぴん **0** がおされたときにこーどをじっこうしよう。``||basic:Basic||`` つーるぼっくすかてごりから ``||basic:show number||`` ぶろっくをどらっぐして、``||input:on pin pressed||`` ぶろっくのなかにいれよう。

```blocks
input.onPinPressed(TouchPin.P0, function() {
    //@highlight
    basic.showNumber(0)
})
```

## {すてっぷ 2}

``||math:Math||`` かてごりから ``||Math:pick random||`` ぶろっくをとって、``||basic:show number||`` ぶろっくの0のかわりにいれよう。

```blocks
input.onPinPressed(TouchPin.P0, function() {
    //@highlight
    basic.showNumber(randint(0, 100))
})
```

## {すてっぷ 3}

らぶましんになまえをつけよう！ ``||basic:Basic||`` つーるぼっくすかてごりから ``||basic:on start||`` ぶろっくをどらっぐして、わーくすぺーすのどこかにおこう。それから ``||basic:show string||`` ぶろっくをとって、``||basic:on start||`` ぶろっくのなかにいれよう。``||basic:show string||`` ぶろっくに "LOVE METER" とにゅうりょくしよう。

```blocks
//@highlight
basic.showString("LOVE METER")
input.onPinPressed(TouchPin.P0, function() {
    basic.showNumber(randint(0, 100))
})
```

## {すてっぷ 4}

こーどをてすとしよう。がめんのmicro:bitしみゅれーた（ひだりした）の **Pin 0** をおしてみよう。0-25 = 🖤 あいなし、26-50 = 🫶 だいしんゆうのあい、51-75 = 💘 しつれんのあい、76-100 = 💖🔥 もえるようなあい！

## {すてっぷ 5}

@boardname@ のきかいをもっていたら、こんぴゅーたにつないで ``|Download|`` ぼたんをくりっくしよう。あんないのとうりにこーどを @boardname@ におくろう。こーどがだうんろーどできたら、かたてで **GND** ぴんをもって、もうかたほうのてで **0** ぴんにさわってみよう。micro:bitの 💓 らぶめーたー 💓 が、からだをとうるあいのでんりゅうをかんじとるよ！

```blockconfig.global
randint(0, 100)
```

```validation.global
# BlocksExistValidator
```

```template
input.onPinPressed(TouchPin.P0, function() {})
```
