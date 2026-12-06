# あかるさめーたー

## はじめに @unplugged

この ぷろぐらむは、あかるさ めーたーを つくるよ。@boardname@ の ひかりせんさーを つかって、
ひかりの りょうを けんち するよ。

## そくていちを ほぞんする

``||basic:forever||`` るーぷの なかで、げんざいの ``||input:light level||`` を いれる へんすう ``||variables:reading||`` を つくろう。

```blocks
let reading = 0
basic.forever(function() {
    reading = input.lightLevel()
})
```

## あかるさを ぐらふにしよう

いま、``||input:light level||`` の ``||variables:reading||`` を ``||led:plot a bar graph||`` に しよう。じょうげんを `255` に せってい しよう。

```blocks
let reading = 0
basic.forever(function() {
    reading = input.lightLevel()
    led.plotBarGraph(reading, 255)
})
```

## あかるさを ちょうせいしよう

しみゅれーたに いって、あかるさの こんとろーるを ちょうせい しながら、ぼうぐらふが かわるのを みよう。

## そくていちを すうじで ひょうじする

``||variables:reading||`` の あたいを ``||basic:show a number||`` する こーどを たそう、
``||input:button A is pressed||`` の ときに ``||logic:if||`` で。

```blocks
let reading = 0
basic.forever(function() {
    reading = input.lightLevel()
    led.plotBarGraph(reading, 255)
    if (input.buttonIsPressed(Button.A)) {
        basic.showNumber(reading)
    }
})
```

## だうんろーどして ためそう

こーどを @boardname@ に だうんろーどして、まわりの あかるさを はかって みよう！