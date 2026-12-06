# まるちさいころ

## {はじめに @unplugged}

![たくさんの @boardname@が さいころを なげている ところ](/static/mb/projects/multi-dice.png)

**むせん** を つかって、みんなで あそべる さいころ げーむを つくろう。**むせん** ぶろっくを つかえば、@boardname@ から べつの @boardname@ へ、むせんで めっせーじを おくれる。

この げーむでは、ふって 「さいころを なげ」、けっかを ほかの @boardname@ に おくる。じぶんの さいころの けっかと おなじか それいじょうの けっかを うけとったら、まけだ。

## {さいころ げーむ}

**さいころ** げーむを つくりなおすことから はじめよう。しょうさいが わからなければ、**さいころ** ちゅーとりあるを もういちど やってみよう。

```blocks
input.onGesture(Gesture.Shake, function () {
    basic.showNumber(randint(1, 6))
})
```

## {さいころの へんすう}

さいころを なげた けっかを へんすうに ほぞんする ひつようが ある。**へんすう** は、@boardname@ の めもりの なかで、すうじのような じょうほうを ほぞんする ばしょのような ものだ。

* **へんすう** つーるぼっくすに いって、``へんすうをついかする...`` を くりっくして あたらしい へんすうを つくる。なまえは **dice** とする。
* ``||variables:set dice to||`` ぶろっくを ついかして、その なかに ``||math:pick random||`` を どらっぐする。
* **へんすう** つーるぼっくすから ``||variables:dice||`` へんすうを ``||basic:show number||`` ぶろっくの なかに どらっぐする。

```blocks
let dice = 0
input.onGesture(Gesture.Shake, function () {
    dice = randint(1, 6)
    basic.showNumber(dice)
})
```

## {さいころを おくる}

``||radio:send number||`` と ``||variables:dice||`` を いれて、``||variables:dice||`` へんすうに ほぞんされた あたいを むせんで おくろう。つかいたい ぐるーぷばんごうを せっていした ``||radio:set group||`` を ``||basic:on start||`` に ついかするのを わすれずに。

```blocks
radio.setGroup(1)
let dice = 0
input.onGesture(Gesture.Shake, function () {
    dice = randint(1, 6)
    basic.showNumber(dice)
    radio.sendNumber(dice)
})
```

## {さいころを うけとる}

``||radio:on received number||`` いべんと ぶろっくを とりだそう。この いべんとは、べつの @boardname@ から むせん めっせーじが とどいた ときに じっこうされる。``||variables:receivedNumber||`` の あたいは、この げーむでは さいころの あたいだ。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
})
```

## {なげた めを たしかめよう}

``||variables:receivedNumber||`` が ``||variables:dice||`` いじょうか てすとするために、``||logic:if||`` ぶろっくを ついかする。
もし そうなら まけだ。がめんに かなしい かおを ひょうじしよう。

```blocks
let dice = 0;
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber >= dice) {
        basic.showIcon(IconNames.Sad)
    }
})
```

## {ためしてみよう！}

しみゅれーたーで **SHAKE** を おしてみると、2つめの @boardname@ が あらわれるのをかくにんしよう。りょうほうの かそうぼーどで げーむを あそべる。

@boardname@ を ふくすう もっている ばあいは、それぞれに こーどを だうんろーどして、ともだちと いっしょに げーむを あそんでみよう！

```blocks
let dice = 0
radio.setGroup(1)
input.onGesture(Gesture.Shake, function () {
    dice = randint(1, 6)
    basic.showNumber(dice)
    radio.sendNumber(dice)
})
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber >= dice) {
        basic.showIcon(IconNames.Sad)
    }
})
```

```package
radio
```
