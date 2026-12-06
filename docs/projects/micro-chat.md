# まいくろちゃっと

## {はじめに @unplugged}

![Two @boardname@ connected via radio](/static/mb/projects/a9-radio.png)

micro:bitの 📻 むせんをつかって、micro:bitどうしで 💬 めっせーじをおくったりうけとったりしよう！

## {すてっぷ 1}

``||radio:Radio||`` つーるぼっくすかてごりから ``||radio:radio set group||`` ぶろっくを ``||basic:on start||`` ぶろっくのなかにどらっぐしよう。これはめっせーじをおくるとおりみちになるよ。おなじぐるーぷにはいっているmicro:bitどうしだけが、めっせーじをおくったりうけとったりできるよ。

```blocks
radio.setGroup(1)
```

## {すてっぷ 2}

``||input:Input||`` つーるぼっくすかてごりから ``||input:on button A pressed||`` ぶろっくをわーくすぺーすにどらっぐしよう。

```blocks
input.onButtonPressed(Button.A, function() {})
```

## {すてっぷ 3}

``||radio:Radio||`` かてごりから ``||radio:radio send string||`` ぶろっくを ``||input:on button A pressed||`` ぶろっくのなかにどらっぐして、めっせーじをにゅうりょくしよう。micro:bitのぼたんAをおすと、このめっせーじがぐるーぷ1にいるちかくのぜんぶのmicro:bitにおくられるよ。

```blocks
input.onButtonPressed(Button.A, function() {
    radio.sendString("Micro Chat!")
})
```

## {すてっぷ 4}

``||radio:Radio||`` かてごりから ``||radio:on radio received string||`` ぶろっくをわーくすぺーすにどらっぐしよう。 

```blocks
radio.onReceivedString(function (receivedString) {
})
```

## {すてっぷ 5}

``||basic:Basic||`` かてごりから ``||basic:show string||`` ぶろっくをとって、``||radio:on radio received string||`` ぶろっくのなかにいれよう。 

```blocks
radio.onReceivedString(function (receivedString) {
    basic.showString("Hello!");
})
```

## {すてっぷ 6}

``||radio:on received string||`` ぶろっくから ``||variables:receivedString||`` へんすうぶろっくをひきだして、``||basic:show string||`` ぶろっくの "Hello!" のかわりにいれよう

```blocks
radio.onReceivedString(function (receivedString) {
    basic.showString(receivedString);
})
```

## {すてっぷ 7}

こーどをてすとしよう！ がめんのmicro:bitしみゅれーたでぼたん **A** をおしてみよう。2つめの @boardname@ があらわれるはずだよ。こんどは **A** をもういちどおしてみよう。2つめのmicro:bitにめっせーじがみえるかな？  ⭐ よくできました！ ⭐ 

```blocks
input.onButtonPressed(Button.A, function() {
    radio.sendString("Micro Chat!");
})
radio.onReceivedString(function (receivedString) {
    basic.showString(receivedString);
})
```

## {すてっぷ 8}

@boardname@ のきかいをもっていたら、こんぴゅーたにつないで ``|Download|`` ぼたんをくりっくしよう。あんないのとうりにこーどを @boardname@ におくろう。micro:bitが2つあったら、それぞれにぷろぐらむをだうんろーどしよう。1つのぼたん **A** をおして、もう1つにめっせーじがとどくかみてみよう！

## {すてっぷ 9}

もっとすすもう - ちがうぼたんをつかって、いろいろなめっせーじ 📝 をおくったり、ちがうむせんぐるーぷにひみつ 🔒 のめっせーじをおくったりしてみよう！

```template
//
```

```package
radio
```
