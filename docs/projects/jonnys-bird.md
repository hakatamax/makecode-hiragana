# じょにーのとり

``||music:play sound||`` ぶろっくを つかうと、めろでぃの かんたんな おとの れつを こえた、ふくざつな おとを つくって ならす ことが できるよ。おとの なみけいを えらんだり、しゅうはすうや おんりょうを かえたり、じぶんの こうかを たしたり できるよ。@boardname@ を ゆらしたり かたむけたり したときに、たのしい とりの おとが なる ぷろぐらむは これだよ！

## かそくどで しゅうはすうを せっていしよう

`X`と `Y` の むきの かそくどは、おとの しゅうはすうを せってい するのに つかわれるよ。``||variables:currFreq||`` と ``||variables:lastFreq||`` と いう なまえの へんすうを 2つ つくろう。1つの へんすうには、`X` の むきの かそくどの にゅうりょくとして、げんざいの しゅうはすうの あたいが はいるよ。もう 1つの へんすうは、まえの しゅうはすうの あたいを おぼえて おくよ。

``||loops:forever||`` ぶろっくを とって、``||variables:set currFreq||`` と ``||variables:set lastFreq||`` の ぶろっくを なかに いれよう。``||variables:set lastFreq||`` の あたいを `0` から ``||variables:currFreq||`` に かえよう。

```blocks
let currfreq = 0
let lastfreq = 0
basic.forever(function () {
    currfreq = 0
    lastfreq = currfreq
})
```

``||math:map from to||`` ぶろっくを、``||variables:set currFreq||`` の あたいの すろっとに いれよう。まっぴんぐする あたいには ``||input:acceleration (mg) x||`` を つかい、`from` の はんいを `-1024` から `1023` に しよう。`to` の はんいを `0` から `5000` に しよう。

```blocks
let currfreq = 0
let lastfreq = 0
basic.forever(function () {
    currfreq = Math.map(input.acceleration(Dimension.X), -1024, 1023, 1, 5000)
    lastfreq = currfreq
})
```

``||music:play sound until done||`` ぶろっくを とって、``||variables:set currFreq||`` と ``||variables:set lastFreq||`` の あいだに いれよう。

```blocks
let currFreq = 0
let lastFreq = 0
basic.forever(function () {
    currFreq = Math.map(input.acceleration(Dimension.X), -1024, 1023, 0, 5000)
    music.playSoundEffect(music.createSoundEffect(WaveShape.Sine, 5000, 0, 255, 0, 500, SoundExpressionEffect.None, InterpolationCurve.Linear), SoundExpressionPlayMode.UntilDone)
    lastFreq = currFreq
})
```

``||music:play sound until done||`` の **(+)** きごうを くりっくして、こうかおんの ぱらめーたを ひろげよう。``||variables:set currFreq||`` から ``||math:map from to||`` ぶろっくを **2** つ ふくせいして、1つを `start frequency` の あたいに、もう 1つを `end frequency` の あたいに いれよう。`end frequency` の あたいの かそくどの むきを `y` の むきに かえよう。

```blocks
let currFreq = 0
let lastFreq = 0
basic.forever(function () {
    currFreq = Math.map(input.acceleration(Dimension.X), -1024, 1023, 0, 5000)
    music.playSoundEffect(music.createSoundEffect(WaveShape.Sine,
        Math.map(input.acceleration(Dimension.X), -1024, 1023, 0, 5000),
        Math.map(input.acceleration(Dimension.Y), -1024, 1023, 0, 5000),
        255,
        0,
        500,
        SoundExpressionEffect.None, InterpolationCurve.Linear), SoundExpressionPlayMode.UntilDone)
    lastFreq = currFreq
})
```

## ながさと おんりょうを たそう

``||music:play sound until done||`` の なかの こうかおん ぶろっくの **(+)** きごうを もういちど くりっくしよう。おんりょうの ぱらめーたが ひょうじ されるよ。

``||math:pick random||`` ぶろっくを **3** つ とりだして、`duration`、`start volume`、`end volume` の あたいに いれよう。`duration` には `40` から `100` の はんいを つかおう。`start volume` と `end volume` の りょうほうには、`0` から `1024` の らんだむな はんいを つかおう。 

```blocks
let currFreq = 0
let lastFreq = 0
basic.forever(function () {
    currFreq = Math.map(input.acceleration(Dimension.X), -1024, 1023, 0, 5000)
    music.playSoundEffect(music.createSoundEffect(WaveShape.Sine,
        Math.map(input.acceleration(Dimension.X), -1024, 1023, 0, 5000),
        Math.map(input.acceleration(Dimension.Y), -1024, 1023, 0, 5000),
        randint(0, 1024),
        randint(0, 1024),
        randint(40, 100),
        SoundExpressionEffect.None, InterpolationCurve.Linear), SoundExpressionPlayMode.UntilDone)
    lastFreq = currFreq
})
```

## こうかを せっていしよう

もういちど、``||music:play sound until done||`` の なかの こうかおん ぶろっくの **(+)** きごうを くりっくしよう。こうかの ぱらめーたが あらわれるよ。`effect` の せっていを `vibrato` に かえて、`interpolation` を `curve` に かえよう。


```blocks
let currfreq = 0
let lastfreq = 0
basic.forever(function () {
    currfreq = Math.map(input.acceleration(Dimension.X), -1024, 1023, 1, 5000)
    music.playSoundEffect(music.createSoundEffect(
    WaveShape.Sine,
    Math.map(input.acceleration(Dimension.X), -1024, 1023, 1, 5000),
    Math.map(input.acceleration(Dimension.Y), -1024, 1023, 1, 5000),
    randint(0, 1024),
    randint(0, 1024),
    randint(40, 100),
    SoundExpressionEffect.Vibrato,
    InterpolationCurve.Curve
    ), 
    SoundExpressionPlayMode.UntilDone)
    lastfreq = currfreq
})
```

## とりが うたっている！

ぷろぐらむを @boardname@ に おくって、ゆらしたり かたむけたり して みよう。とりが うたって いるよ！