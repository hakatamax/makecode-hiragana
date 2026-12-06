# だいやるしきらじお

かいせんしき だいやる でんわは、さいしんの てくのろじーの はやりでは ないかも しれないけれど、@boardname@ と くみあわせれば、まだまだ つかえるよ。こんな こっとうひんを まだ もって いる らっきーな ひとは、この がいどに したがって、21せいきに よみがえらせよう。

![@boardname@に つないだ だいやるしき でんわ](/static/mb/projects/rotary-dial-radio/final.jpg)

この がいどは、1945ねんの かいせんしき だいやるを @boardname@ の むせん えんこーだーに かえるのに つかった、めもと てくにっくの にっし だよ。これは **りばーすえんじにありんぐ** の れいで、えんじにあの たからさがし みたいな ものだよ。

### ~ hint

### あんぜんに きをつけよう

でんき そうちを あけたり あつかったり するのは、とても きけん なことが あるよ。すべての でんげんを ぬくことを たしかめよう。なにを して いるか わからない ときは、かべの でんげん こんせんと（AC）に ちかづかないで。

### ~

## ぱるすだいやるとは？


したの でんわは、1945ねんの べるぎーの かいせんしき だいやる でんわだよ。ほんとうに おもくて、だいやるが まわるときに すてきな かちかちという おとが するよ。

![こっとうひんの だいやるしき でんわ](/static/mb/projects/rotary-dial-radio/oldphone.jpg)

「かいせんしき だいやる でんわ」に ついて Wikipediaを みれば、「ぱるすだいやる」(https://en.wikipedia.org/wiki/Pulse_dialing) と よばれる ほうしきで うごいて いたことが すぐ わかるよ。かんたんに いうと、だいやるの しくみが まわりながら かいろを あけたり しめたり して、でんわせんに でんき ぱるすの れつを おくる。すうじ 1には ぱるす 1つ、すうじ 2には ぱるす 2つ、と いうように。（ねえ、0は どうなるの？）

## でんわの なかを しらべる

うれしいことに、でんわの そこは ればーを おすだけで かんたんに はずれる。なかみが みえるよ。でんわを ならす 2つの おおきい べるや、ほかの こんでんさや かいろが みえるよ。 

![だいやるしき でんわの なか](/static/mb/projects/rotary-dial-radio/guts.jpg)

いちばん おもしろいのは、けーすの せんよう の 2つの あなの ちかくに、8つの たんしが あること。

* りょうがわの 2つの たんしは、くろい せんで つながっている。これは たぶん ぐらうんどの せん。
* でんわせんは なかったが、せんよう の あなは のこっている。でんわせんには すこし でんきが ながれているので、その たんしに でんきを いれてみる。
* 3つの たんしが はんどせっとに つかわれているようなので、まいくや すぴーかーの しんごうが ながれているはず。その 1つずつを ためしてみる。

ここまでで、せんを「しらべる」ための じょうほうが そろった。うまく すれば ぱるすが みえるかも。（たからさがし みたいだと いったよね？）

## せんを しらべる

でんき えんじにあは「すこーぷ」と よばれる どうぐを つかって、せんの うえの でんき しんごうを「みる」よ。わたしたちの ばあい、でんわが だいやるしたときに でる ぱるすを みたい。すこーぷは ないので、かわりに @boardname@ を つかうよ。

わにぐちくりっぷ 3つを つかって、@boardname@ を でんわに つなぐよ:

* **GND** ぴんは、ぐらうんど たんしに つなぐ
* **3v** ぴんは、でんわせんの ぷらす たんしに つなぐ
* **P0** は、へっどせっとの せんの 1つに つなぐ（**GND** ではないほう）

![はいせん](/static/mb/projects/rotary-dial-radio/wired.jpg)

MakeCodeでは、**P0** の あなろぐにゅうりょくを よんで がめんに かく ぷろぐらむを あっぷろーど するよ。@boardname@ を ぺありんぐ すれば、こんそーるがめんでも でーたが みられるよ。

```blocks
basic.forever(function () {
    led.plotBarGraph(
    pins.analogReadPin(AnalogPin.P0),
    1023
    )
})
```

だいやるを ゆっくり うごかして みよう…かちっ、かちっと、ぱるすが みえる はずだよ。たとえば、しんごうが たかく なったり ひくく なったり するよ。なにも みえない ときは、ほかの けーぶるを ためし つづけよう。あせらずに、あきらめないで。

https://youtu.be/po9o77IEDaI

## ぱるすを けんちする

@boardname@ は、**P0** の でんき しんごうが ひくく なったり たかく なったり したときに いべんとを おこせるよ。これが いちばん たいせつな すてっぷで、ぱるすを せいかくに けんち して かぞえる ことが できるよ。つぎの ぷろぐらむを でんわで ためして みよう。だいやるを うごかすと、せんが たかく なったり ひくく なったり するのに あわせて、1つめの LEDが ついたり きえたり するのが みえるよ。

```blocks
pins.onPulsed(DigitalPin.P0, PulseValue.High, function () {
    led.plot(0, 0)
})
pins.onPulsed(DigitalPin.P0, PulseValue.Low, function () {
    led.unplot(0, 0)
})
```

## ぱるすを かぞえる

ぱるすを けんち できるように なったので、へんすうを つかって ぱるすを かぞえる ことも できるよ。この てすと ぷろぐらむでは、たかい ぱるすの たびに **pulseCount** へんすうに 1を たして、**A** ぼたんを おすと すうじを ひょうじ するよ。すうじを だいやるして みて、それから Aを おして みよう。

```blocks
let pulseCount = 0
input.onButtonPressed(Button.A, function () {
    basic.showNumber(pulseCount)
    pulseCount = 0
})
pins.onPulsed(DigitalPin.P0, PulseValue.High, function () {
    led.plot(0, 0)
})
pins.onPulsed(DigitalPin.P0, PulseValue.Low, function () {
    led.unplot(0, 0)
    pulseCount += 1
})
```

## けたと すうじ

つぎの しごとは、1けたの ぱるすが おわったことを けんち して、さいごの すうじを きろく すること。でんわは 1けた ごとに ぱるすの れつ（ふつう 1びょうに 10こ）を つくるよ。つぎの けたの ために だいやるを もどす あいだ、せんの うえでは なにも おこらない じかんが あるよ。でこーだーが、たとえば 200ms の あいだ せんの うえで なにも おこらないことを けんち したら、れつが おわったと かんがえて、その けたを ほぞん するよ。

ぼたん **A** を つかう かわりに、さいごの ぱるすからの けいか じかんを みはからう **forever** るーぷを たすよ。 
ぱるすが あり（``pulseCount > 0``）**かつ**、さいごの ぱるすから 200ms いじょう たって いれば、すうじが 1つ きまったので、おくる ことが できるよ。 

```blocks
let pulseCount = 0
let lastPulseMs = 0
pins.onPulsed(DigitalPin.P0, PulseValue.High, function () {
    led.plot(0, 0)
})
pins.onPulsed(DigitalPin.P0, PulseValue.Low, function () {
    led.unplot(0, 0)
    pulseCount += 1
    lastPulseMs = input.runningTime()
})
basic.forever(function () {
    if (pulseCount > 0 && lastPulseMs - input.runningTime() > 200) {
        radio.sendNumber(pulseCount)
        basic.showNumber(pulseCount)
        pulseCount = 0
    }
})
```

## 0は どうなるの？

いい しつもん！ ``0`` は とくべつな ばあいで、10この ぱるすで あらわされる。だから、でこーだーを それに あうように なおす ひつようが あるよ。

```blocks
let pulseCount = 0
let lastPulseMs = 0
pins.onPulsed(DigitalPin.P0, PulseValue.High, function () {
    led.plot(0, 0)
})
pins.onPulsed(DigitalPin.P0, PulseValue.Low, function () {
    led.unplot(0, 0)
    pulseCount += 1
    lastPulseMs = input.runningTime()
})
basic.forever(function () {
    if (pulseCount > 0 && lastPulseMs - input.runningTime() > 200) {
        if(pulseCount == 10) {
            pulseCount = 0
        }
        radio.sendNumber(pulseCount)
        basic.showNumber(pulseCount)
        pulseCount = 0
    }
})
```

## すうじと そのほか

ぷろぐらむを よくするのは、きみへの ちょうせん（たからさがし）として のこして おくよ。つぎの ぷろぐらむは、さいしょの ちょうさの けっかで、すうじの あいだに 3びょう まって、すうじ ぜんたいを むせんで おくり、がめんで にゅうりょくした けたすうを ひょうじ するよ。これは れいに すぎないから、じぶんの くふうを しても いいよ！

https://youtu.be/gW6rLH7qH5Q

```blocks
pins.onPulsed(DigitalPin.P0, PulseValue.High, function () {
    led.plot(0, 0)
})
function plotIndex (i: number, on: boolean) {
    row = Math.idiv(i, 5)
    col = i % 5
    if (on) {
        led.plot(col, row)
    } else {
        led.unplot(col, row)
    }
}
function codeDots () {
    for (let index = 0; index <= 4; index++) {
        led.plot(index, 2)
    }
    for (let index2 = 0; index2 <= 9; index2++) {
        plotIndex(15 + index2, index2 < code.length)
    }
}
pins.onPulsed(DigitalPin.P0, PulseValue.Low, function () {
    led.unplot(0, 0)
    if (lastPulseMs == 0) {
        pulseCount = 0
        lastPulseMs = input.runningTime()
    } else if (input.runningTime() - lastPulseMs > 85) {
        pulseCount += 1
        lastPulseMs = input.runningTime()
    }
})
let codeNumber = 0
let lastDigitMs = 0
let col = 0
let row = 0
let pulseCount = 0
let code = ""
let lastPulseMs = 0
radio.setGroup(1)
lastPulseMs = 0
code = ""
pulseCount = 0
basic.forever(function () {
    if (lastPulseMs > 0 && input.runningTime() - lastPulseMs >= 250) {
        led.plot(1, 0)
        if (pulseCount == 10) {
            pulseCount = 0
        }
        code = "" + code + convertToText(pulseCount)
        lastPulseMs = 0
        lastDigitMs = input.runningTime()
    } else if (lastPulseMs == 0 && (code.length > 0 && (code.length == 10 || input.runningTime() - lastDigitMs >= 3000))) {
        led.plot(2, 0)
        codeNumber = parseFloat(code)
        for (let index = 0; index < 1; index++) {
            radio.sendNumber(codeNumber)
            basic.pause(10)
        }
        basic.clearScreen()
        basic.showNumber(codeNumber)
        basic.clearScreen()
        code = ""
        lastPulseMs = 0
    } else {
        led.unplot(1, 0)
        led.unplot(2, 0)
    }
    codeDots()
})
```

```package
radio
```