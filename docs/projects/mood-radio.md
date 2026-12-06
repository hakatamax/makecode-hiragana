# きぶんらじお

## @description むせんを つかった みに きぶんめっせーじ あぷり

![@boardname@が きぶんを おくりあっている ところ](/static/mb/projects/mood-radio.png)

この ぷろじぇくとは、[むせん](/reference/radio) を つかって、じぶんの きぶんを ほかの @boardname@ と わかちあう。
``A`` を おすと、ともだちには **えがお** の かおが みえる。``B`` を おすと、**こまったかお** の かおが みえる。

## えがおを おくる

@boardname@ は きぶんは わからないが、すうじは とても とくいだ。じっさい、でんわが てきすと めっせーじを おくるように、
むせん あんてなを つかって @boardname@ の かんで すうじを おくることが できる。

ぼたん ``A`` が おされた ときに すうじを おくる ぶろっくを ついかしよう。`0` は **えがお** を おくるための 「きぶんこーど」だと かていする。

```blocks
radio.setGroup(1)
input.onButtonPressed(Button.A, function () {
    radio.sendNumber(0)
    basic.showIcon(IconNames.Happy)
})
```

## えがおを うけとる

あたらしい 「きぶん」めっせーじが きた ときに いつでも こーどを じっこうする、``||radio:on received number||`` ぶろっくを ついかする。
``receivedNumber`` へんすうには、おくられた すうちが はいっている。`0` は
**えがお** だと きめたので、この あいこんを ひょうじするために じょうけんつきの ``||logic:if then||`` ぶんを ついかする。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        basic.showIcon(IconNames.Happy)
    }
})
```

## こまったかおを おくる

めっせーじんぐ あぷりに もう 1つ きぶんを ついかするのも、どうようの ほうほうで できる。「きぶんこーど」の `1` は **こまったかお** を いみすると きめよう。``B`` ぼたんの いべんとを ついかして、その こーどを おくることが できる。

```blocks
input.onButtonPressed(Button.B, function () {
    radio.sendNumber(1)
    basic.showIcon(IconNames.Sad)
})
```

``||radio:on received number||`` いべんとが はっせいしたら、**こまったかお** の 「きぶんこーど」を しょりするために、もう 1つ じょうけんつきの ``||logic:if then||`` ぶんを ついかする。

```blocks
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        basic.showIcon(IconNames.Happy)
    }
    if (receivedNumber == 1) {
        basic.showIcon(IconNames.Sad)
    }
})
```

いじょうだ。ふくすうの @boardname@ に こーどを だうんろーどして、ためしてみよう！

## ちょうせん

あたらしい こーどを ついかして、``||input:on shake||`` いべんとを つかって おくってみよう。

## かんせいした ぷろぐらむ

```blocks
radio.setGroup(1)
input.onButtonPressed(Button.A, function () {
    radio.sendNumber(0)
    basic.showIcon(IconNames.Happy)
})
input.onButtonPressed(Button.B, function () {
    radio.sendNumber(1)
    basic.showIcon(IconNames.Sad)
})
radio.onReceivedNumber(function (receivedNumber) {
    if (receivedNumber == 0) {
        basic.showIcon(IconNames.Happy)
    }
    if (receivedNumber == 1) {
        basic.showIcon(IconNames.Sad)
    }
})
```

```package
radio
```