# あなろぐぴんてすたー

この ぷろぐらむを つかって、ぴん ``P0`` から よんだ あなろぐの あたいを ぐらふに しよう。
``A`` を おすと、がめんに あたいが すくろーる するよ。

```blocks
let reading = 0
basic.forever(function () {
    reading = pins.analogReadPin(AnalogPin.P0)
    led.plotBarGraph(
        reading,
        1023
    )
    if (input.buttonIsPressed(Button.A)) {
        basic.showNumber(reading)
    }
})
```
