# さーぼちょうせい

この ぷろぐらむを つかって、さーぼの かくどを ちょうせい しよう。
``A`` を おすと かくどが 5 へり、``B`` を おすと
5 ふえるよ。

げんざいの かくどは、るーぷの なかで がめんに
ひょうじ されて いるよ。

```blocks
let angle = 90
input.onButtonPressed(Button.A, function () {
    angle = Math.max(0, angle - 5)
    pins.servoWritePin(AnalogPin.P0, angle)
    led.stopAnimation()
})
input.onButtonPressed(Button.B, function () {
    angle = Math.min(180, angle + 5)
    pins.servoWritePin(AnalogPin.P0, angle)
    led.stopAnimation()
})
basic.forever(function () {
    basic.showNumber(angle)    
})
pins.servoWritePin(AnalogPin.P0, angle)
```

## こちらも みてね

[Brief Guide to Servos](https://kitronik.co.uk/blogs/resources/servos-brief-guide)
