# すきゃなー

## ぷろじぇくとの じゅんび

この ぷろじぇくとは、**microturtle** かくちょうきのうを つかうよ。うごくように するには、ぷろじぇくとに たす ひつようが あるよ。

* あたらしい ぷろじぇくとを つくる
* ぎあの めにゅーを くりっくして **かくちょうきのう** を くりっくする
* **microturtle** かくちょうきのうを えらぶ

ぷろじぇくとを よみこみなおすと、ぶろっくの なかに **たーとる** かてごりが みえるように なります。

## こーど

たーとるは、がめんを なんども なんども すきゃん するよ。

```blocks
turtle.setPosition(0, 0)
turtle.turnRight()
turtle.setSpeed(20)
basic.forever(function () {
    turtle.forward(4)
    turtle.turnRight()
    turtle.forward(1)
    turtle.turnRight()
    turtle.forward(4)
    turtle.turnLeft()
    turtle.forward(1)
    turtle.turnLeft()
})
```

```package
microturtle=github:Microsoft/pxt-microturtle#v0.0.9
```
