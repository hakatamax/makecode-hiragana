# しかく

## はじめに @unplugged

LEDくらい ちいさい、かそうの たーとるが いて、めいれいで うごかせる と そうぞう して みよう。この ちゅーとりあるでは、たーとるの つかいかたと、しかくの かきかたを まなぶよ。

## たーとるを うごかす

たーとるは、がめんの まんなかから、うえを むいて すたーと するよ。``||turtle:forward||`` ぶろっくを おいて、うえに うごかそう。

```blocks
turtle.forward(1)
```

## まがって すすむ

たーとるを まわすために ``||turtle:turnRight||`` を おいて、また うごくように もう 1つ ``||turtle:forward||`` ぶろっくを おこう。

```blocks
turtle.forward(1)
turtle.turnRight()
turtle.forward(1)
```

## しかくを かく

``||turtle:turnRight||`` と ``||turtle:forward||`` の ぶろっくを じゅうぶん たすと、たーとるは やがて しかくを かくよ。 

ぶろっくを ``||input:on button pressed||`` の なかに いれると、こーどを かんたんに もういちど うごかせるよ。

```blocks
input.onButtonPressed(Button.A, function() {
    turtle.forward(1)
    turtle.turnRight()
    turtle.forward(1)
    turtle.turnRight()
    turtle.forward(1)
    turtle.turnRight()
    turtle.forward(1)
    turtle.turnRight()
})
```

## "for" で くりかえす

しかくを かくのに ひつような ぶろっくの くりかえしの ぱたーんに きづいた？ ``for`` るーぷを つかって、`index` の じょうげんを **3** に すると、おなじ ことが できるよ。

```blocks
input.onButtonPressed(Button.A, function() {
    for(let index = 0; index <= 3; index++) {
        turtle.forward(1)
        turtle.turnRight()
    }
})
```

## あしあとを のこす

たーとるには、LEDを つけられる **ぺん** が あるよ。``||turtle:pen||`` ぶろっくを たすと、たーとるが うごくときに あしあとが のこるよ。

```blocks
input.onButtonPressed(Button.A, function() {
    turtle.pen(TurtlePenMode.Down)
    for(let index = 0; index <= 3; index++) {
        turtle.forward(1)
        turtle.turnRight()
    }
})
```

```blockconfig.global
for(let index = 0; index <= 3; index++) {}
```

```package
microturtle=github:Microsoft/pxt-microturtle#v0.0.9
```
