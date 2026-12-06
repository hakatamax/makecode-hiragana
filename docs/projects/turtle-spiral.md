# らせん

## ぷろじぇくとの じゅんび

この ぷろじぇくとは、**microturtle** かくちょうきのうを つかうよ。うごくように するには、ぷろじぇくとに たす ひつようが あるよ。

* あたらしい ぷろじぇくとを つくる
* ぎあの めにゅーを くりっくして **かくちょうきのう** を くりっくする
* **microturtle** かくちょうきのうを えらぶ

ぷろじぇくとを よみこみなおすと、ぶろっくの なかに **たーとる** かてごりが みえるように なります。

## こーど

がめんの まんなかへ うずを まきながら すすみ、また もどってくる たーとる。

```blocks
turtle.setPosition(0, 0)
turtle.turnRight()
basic.forever(function () {
    for (let index = 0; index <= 4; index++) {
        turtle.forward(4 - index)
        turtle.turnRight()
    }
    for (let index = 0; index <= 4; index++) {
        turtle.turnLeft()
        turtle.back(index)
    }
})
```

```package
microturtle=github:Microsoft/pxt-microturtle#v0.0.9
```
