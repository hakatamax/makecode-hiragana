# LEDのかれる

## ~avatar avatar

かれるがLEDあーとをつくるのをてつだおう！

## ~

**Karel the LED** はみぎにまがれないけれど、すてきなLEDあーとをつくれるよ！

![](/static/mb/projects/karel/hi.png "こんにちは")

このかつどうのもくひょうは、したにしめすJavaScriptこーどを @boardname@ にだうんろーどすることです。
それから、そのぷろぐらむをつかって、あたらしいせいとに @boardname@ をしょうかいします。
こんかいはせいとはこーどをかきません。ぼーどになれるゆーざーになります。

## あそびかた

* ``A button`` **ひだりをむく**  
>なにもえがかず、かれる（てんめつするLED）のむきをかえるだけです
* ``B button`` **まえにすすむ**  
>かれるを1ほまえにすすめて、うしろのLEDをつけたままにします
* ``shake`` **じゃんぷ**  
>うしろのLEDをつけずに、かれるを1ほまえにすすめます
* ``A+B button`` **かれるをかくす**  
>さくひんがかんせいしたときにつかうもので、かれる（てんめつするLED）をみせたりかくしたりします
* ``Reset button`` **ぼーどをけしてさいしょから**  
>ぷろぐらむをさいしょからやりなおして、ぼーどをけします

**ちゅうい：** さいしょからやりなおすいがいに、けすほうほうはありません。

## もようを かいてみよう

**A**、**B**、**shake** をつかって、したのもようのそれぞれがつくれるかみてみよう。ちゃれんじがかんせいしたら、**A** と **B** をどうじにおしてかれるをかくそう。
じぶんでかんがえるもようについては、どのLEDをつけたいかきめてから、そのでざいんをかれるでつくろう。

### うずまき
![](/static/mb/projects/karel/spiral.png "うずまき")

### みぎまがり
![](/static/mb/projects/karel/right-turn.png "みぎまがり")

### め
![](/static/mb/projects/karel/eyes.png "め")

### すまいる

![](/static/mb/projects/karel/smile.png "すまいる")

### ちぇっく

![](/static/mb/projects/karel/check.png "ちぇっく")

### なまえの さいしょの もじ

LEDでじぶんのなまえのさいしょのもじをつくるほうほうをかんがえよう。  

```sim
basic.forever(function () {
    basic.showAnimation(`
    # # # . . # # # . . # # # . . # # # . .
    . . . . . # . . . . # . . . . # . . # .
    . . . . . # . . . . # . . . . # . . # .
    . . . . . # . . . . # . . . . # . . # .
    . . . . . # . . . . # # # . . # # # . .
    `)
    basic.pause(1000)
    basic.clearScreen()
    basic.pause(1000)
})
```

### じぶんの でざいん！

たのしいものをつくろう！

```sim
basic.forever(function () {
    basic.showAnimation(`
    # . . . . # . . . . # . . . . # . . . . # . . . . # . . . .
    . . . . . # . . . . # . . . . # . . . . # . . . # # . # # #
    . . . . . # . . . . # . . . . # . . . . # . . . # # . # . #
    . . . . . # . . . . # . . . . # . . . . # . . . # # . . . #
    . . . . . # . . . . # # # # # # # # # # # # # # # # # # # #
    `)
    basic.pause(1000)
    basic.clearScreen()
    basic.pause(1000)
})
```

LEDのかれるとあそんでくれてありがとう！

## LEDのかれるを こーどする

このこーどをJavaScriptえでぃたにこぴーして、それからぼーどにだうんろーどしよう。

**ちゅうい：** このぷろじぇくとでは、こーどをてでこぴーして、えでぃたのJavaScriptがめんにいれるひつようがあります。

```typescript
class Board {
    public isKarelActive: boolean
    public karelX: number
    public karelY: number

    public ledState: Image
    private karelDirection: Direction

    constructor() {
        this.isKarelActive = true
        this.karelX = 2
        this.karelY = 2
        this.karelDirection = Direction.UP
        this.ledState = images.createImage(`
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            . . . . .
            `)
    }

    pressedA() {
        if (!this.isKarelActive) {
            return
        }
        this.karelDirection = (this.karelDirection + 1) % 4
    }

    pressedB() {
        if (!this.isKarelActive) {
            return
        }
        this.ledState.setPixel(this.karelX, this.karelY, true)
        this.moveKarel()
    }

    shake() {
        if (!this.isKarelActive) {
            return
        }
        this.moveKarel()
    }

    private moveKarel() {
        if (!this.isKarelActive) {
            return
        }
        switch (this.karelDirection) {
            case Direction.UP:
                if (this.karelY > 0) {
                    this.karelY -= 1
                }
                break
            case Direction.LEFT:
                if (this.karelX > 0) {
                    this.karelX -= 1
                }
                break
            case Direction.DOWN:
                if (this.karelY < 4) {
                    this.karelY += 1
                }
                break
            case Direction.RIGHT:
                if (this.karelX < 4) {
                    this.karelX += 1
                }
                break
        }
    }

    pressedAB() {
        this.isKarelActive = !this.isKarelActive
    }

    update() {
        this.ledState.showImage(0)
    }
}
const board = new Board()
enum Direction {
    UP = 0,
    LEFT,
    DOWN,
    RIGHT
}
input.onButtonPressed(Button.B, function () {
    board.pressedB()
    board.update()
})
input.onGesture(Gesture.Shake, function () {
    board.shake()
    board.update()
})

input.onButtonPressed(Button.A, function () {
    board.pressedA()
    board.update()
})
input.onButtonPressed(Button.AB, function () {
    board.pressedAB()
    board.update()
})
basic.forever(function () {
    if (board.isKarelActive) {
        led.toggle(board.karelX, board.karelY)
        basic.pause(500)
    }
})
```

## つくったひとについて

このぷろじぇくと** は、[Rose-Hulman Institute of Technology](https://www.rose-hulman.edu/academics/faculty/fisher-david-fisherds.html) のきょうじゅである Dr. David Fisher がきぞうしました。Dr. Fisher はきょういくようろぼっとをいとし、[Connecting with Code](https://connectingwithcode.org) とよばれるなつのきゃんぷなど、さまざまなふきゅうぷろぐらむかつどうをいっており、さんかしゃぜんいんに @boardname@ をわたしています。

**v1** へのあっぷぐれーどは MakeCode ちーむによるものです。
