# とうひょうましん

## ~ avatar

たくさんの @boardname@ を つかって とうひょうましんを つくろう！

## ~

https://youtu.be/77HOqf8BaNg

この ぷろじぇくとでは、ぷれいやーの @boardname@ に **とうひょう** ぷろぐらむを よみこむ。ぷれいやーは ぼたんで ``yes`` か ``no`` の どちらかに とうひょうし、 
とうひょうは むせんで **だっしゅぼーど** の @boardname@ に おくられる。 
だっしゅぼーどは、ぷれいやー 1にんに LED を 1つ わりあて、とうひょうに おうじて つけたり けしたりする。

## とうひょうするひとの ぷろぐらむ

ぼたん ``A`` は 「いいえ」の とうひょう、``B`` は 「はい」の とうひょうだとすると、とうひょうぷろぐらむは つぎのように うごく:

### 「いいえ」の とうひょうを おくる

ぼたん ``A`` が おされると、すうじの ``0`` が むせんで おくられ、がめんに ``X`` の きごうが ひょうじされる。

```block
input.onButtonPressed(Button.A, function () {
    radio.sendNumber(0)
    basic.showIcon(IconNames.No)
})
```

### 「はい」の とうひょうを おくる

ぼたん ``B`` が おされると、すうじの ``255`` が むせんで おくられ、がめんに ``Y`` の きごうが ひょうじされる。

```block
input.onButtonPressed(Button.B, function () {
    radio.sendNumber(255)
    basic.showIcon(IconNames.Yes)
})
```

### ききの しりあるばんごうを せっとする

とうひょうを ついせきするために、むせんで ききの しりあるばんごうも そうしんするよう つたえる。

```block
radio.setTransmitSerialNumber(true)
```
### むせんの ぐるーぷを せっとする

つうしんに つかう ぐるーぷとして、``4`` を にんいに えらぶ。

```block
radio.setGroup(4)
```

ぜんぶの ぶひんを あわせると、とうひょうぷろぐらむの かんせいかたちは こちら:

```blocks
input.onButtonPressed(Button.A, function () {
    radio.sendNumber(0)
    basic.showIcon(IconNames.No)
})
input.onButtonPressed(Button.B, function () {
    radio.sendNumber(255)
    basic.showIcon(IconNames.Yes)
})
radio.setGroup(4)
radio.setTransmitSerialNumber(true)
basic.showIcon(IconNames.Ghost)
```

## だっしゅぼーど

だっしゅぼーどの こーどは [むせん だっしゅぼーど](/examples/radio-dashboard) の れいに ある。

その れいの こーどを、けっかを ひょうじするのに つかう @boardname@ に だうんろーどしよう。

だっしゅぼーどが @boardname@ から めっせーじを うけとると、その ぼーどようの ぴくせるを みつけて (おぼえて)、
うけとった すうじを LED の あかるさとして つかう。

しばらく ぼーどから めっせーじを うけとっていない と、その ぴくせるは てんめつし はじめる。もっと じかんが へつと、たんに きえる。 

```package
radio
```
