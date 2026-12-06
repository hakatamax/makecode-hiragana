# かそくどぐらふ

## はじめに @unplugged

``||led:plot bar graph||`` は、がめんを つかって あたいの _おおきさ_（すうじが ぷらすか まいなすかは かんけいなく、どれくらい おおきいか）を ひょうじ するよ。これは、せんさーから かえってくる でーたを りかい するのに とても よい どうぐだよ… かそくどせんさー みたいに ね。

## かそくど

``||basic:forever||`` るーぷの なかで、LEDの うえに ``x`` の むきの ``||input:acceleration||`` を ``||led:plot||`` しよう。

```blocks
basic.forever(function() {
    led.plotBarGraph(
        input.acceleration(Dimension.X),
        0
    )
})
```

## こんそーる

``||led:plot bar graph||`` ぶろっくの **(+)** を くりっくして ひろげよう。``||led:serial write||`` ぱらめーたが あらわれ、**ON** に せってい されているよ。すこしすると、しみゅれーたの ちかくに **でーたをひょうじ** ぼたんが あらわれるよ。それを くりっくすると、ぶろっくが じかんと ともに かいた あたいの ぐらふが みられるよ。ぼーどの うえに かーそるを のせて、``x`` の むきに ちからを かけて みよう。

```blocks
basic.forever(function() {
    led.plotBarGraph(
        input.acceleration(Dimension.X),
        0,
        true
    )
})
```

## さいだいち

さいだいちを してい すると、ぶろっくは でーたを もっと うまく ひょうじ できるよ。 
たとえば、``1000`` mgを こえる あたいは こないと、ぶろっくに つたえる ことが できるよ。

```blocks
basic.forever(function() {
    led.plotBarGraph(
        input.acceleration(Dimension.X),
        1000,
        true
    )
})
```

## ほかの せんさー

この ぶろっくは、ほとんど どんな でーたにも つかえるよ。ためして みよう！ かわりに、``||basic:forever||`` の なかで ``||input:light level||`` を かいて みよう。しみゅれーたで ひかりせんさーを あそんで みよう。 

```blocks
basic.forever(function() {
    led.plotBarGraph(
        input.lightLevel(),
        0,
        true
    )
})
```

## だうんろーどして ためそう

こーどを @boardname@ に だうんろーどして、せんさーを てすと しよう。

```template
basic.forever(function() {})
```