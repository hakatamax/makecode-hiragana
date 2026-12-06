# ほすうけい

## micro:bitで ほすうを かぞえよう！ @unplugged

![あしに つけた @boardname@](/static/mb/projects/step-counter.png)

@boardname@ を ほすうけい（ぺどめーたーとも いう）に かえよう。うんどうせんさー（かそくどせんさーとも いう）を つかって、micro:bitで 1ぽ あるいた ときを はかるよ。

## {すてっぷ 1}

まず、ほすう 🦶 を きろくする へんすうを つくろう。へんすうは あたいを いれる いれもの だよ。  
つーるぼっくすの ``||variables:Variables||`` かてごりを くりっくしよう。**へんすうをついかする** ぼたんを くりっくしよう。あたらしい へんすうに "steps" と いう なまえを つけて、OKを くりっくしよう。

## {すてっぷ 2}

つーるぼっくすの ``||variables:Variables||`` かてごりを くりっくしよう。あたらしい ぶろっくが ふえて いるのが わかるよ。``||variables:set steps||`` ぶろっくを ``||basic:on start||`` ぶろっくの なかに どらっぐ しよう。これで、ぷろぐらむが はじまるときに ``||variables:steps||`` へんすうの あたいが **0** に なるよ。

```blocks
let steps = 0
```

## {すてっぷ 3}

micro:bitが ゆれる たびに、1ほを きろく しよう。つーるぼっくすの ``||input:Input||`` かてごりを くりっくしよう。``||input:on shake||`` ぶろっくを わーくすぺーすに どらっぐして、すきな ばしょに おこう。

```blocks
input.onGesture(Gesture.Shake, function () {})
```

## {すてっぷ 4}

つーるぼっくすの ``||variables:Variables||`` かてごりを くりっくしよう。``||variables:change steps||`` ぶろっくを ``||input:on shake||`` ぶろっくの なかに どらっぐ しよう。これで、micro:bitを ゆらす（または 1ぽ あるく）たびに、``||variables:steps||`` へんすうの あたいに 1が たされるよ。

```blocks
let steps = 0
input.onGesture(Gesture.Shake, function () {
    steps += 1
})
```

## {すてっぷ 5}

あるいた ほすうを ひょうじ しよう。つーるぼっくすの ``||basic:Basic||`` かてごりを くりっくしよう。``||basic:show number||`` ぶろっくを ``||input:on shake||`` ぶろっくの なかに、``||variables:change steps||`` ぶろっくの したに どらっぐ しよう。

```blocks
let steps = 0
input.onGesture(Gesture.Shake, function () {
    steps += 1
    basic.showNumber(0)
})
```

## {すてっぷ 6}

つーるぼっくすの ``||variables:Variables||`` かてごりを くりっくしよう。``||variables:steps||`` ぶろっくを ``||basic:show number||`` ぶろっくの なかに どらっぐして、すうじ **0** と いれかえよう。

```blocks
let steps = 0
input.onGesture(Gesture.Shake, function () {
    steps += 1
    basic.showNumber(steps)
})
```

## {すてっぷ 7}

こーどを てすと しよう！ がめんの micro:bit しみゅれーたの しろい **SHAKE** ぼたんを おすか、しみゅれーたの うえで かーそるを すばやく いったり きたり させよう。micro:bitの ほすうが ふえて いくのが みえる？ ⭐ よく できた！ ⭐

## {すてっぷ 8}

@boardname@ が あれば、こんぴゅーたに つないで ``|Download|`` ぼたんを くりっくしよう。がめんの しじに したがって、こーどを @boardname@ に おくろう。こーどが だうんろーど できたら、micro:bitに でんちぱっくを つけて、くつしたに いれよう。あるいて みよう。micro:bitは ほすうを かぞえて いる？

## {すてっぷ 9}

もっと すすもう - micro:bitは じぶんが はしれる はやさで かぞえられない ことに きづくかも。それは、micro:bitが すうじを ひょうじ している あいだに おくれが あるから。なおすには、ひんとを くりっくして べつの かいけつほうを みよう。@boardname@ の かそくどせんさーの はたらきは、[この びでお](https://youtu.be/byngcwjO51U) を みると もっと わかるよ。

```blocks
let steps = 0
input.onGesture(Gesture.Shake, function () {
    steps += 1
    led.stopAnimation()
})
basic.forever(function() {
    basic.showNumber(steps)
})
```