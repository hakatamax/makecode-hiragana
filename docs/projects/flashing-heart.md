# てんめつはーと

## てんめつはーとを つくろう @unplugged

micro:bitのらいとで、てんめつするはーとのあにめーしょんをつくろう！ 💖

![LEDの はーとの かたち](/static/mb/projects/flashing-heart/sim.gif)

## {すてっぷ 1 @fullscreen}

つーるぼっくすの ``||basic:Basic||`` かてごりをくりっくしよう。 
``||basic:show leds||`` ぶろっくを ``||basic:forever||`` ぶろっくのなかにどらっぐしよう。 
それから ``||basic:show leds||`` ぶろっくのしかくをくりっくして、はーとのかたちをえがこう。

![ぶろっくを どらっぐして はーとを かく あにめーしょん](/static/mb/projects/flashing-heart/showleds.gif)

## {すてっぷ 2}

もう1つ ``||basic:show leds||`` ぶろっくを、さいしょのぶろっくのしたにどらっぐしよう。

```blocks
basic.forever(function() {
    basic.showLeds(`
        . # . # .
        # # # # #
        # # # # #
        . # # # .
        . . # . .`);
    basic.showLeds(`
        . . . . .
        . . . . .
        . . . . .
        . . . . .
        . . . . .`);
})
```

## {すてっぷ 3}

がめんの @boardname@ をみてみよう。はーとがてんめつするあにめーしょんがみえるかな？ ⭐ よくできました！ ⭐ 

## {すてっぷ 4}

@boardname@ のきかいをもっていたら、こんぴゅーたにつないで ``|Download|`` ぼたんをくりっくしよう。あんないのとうりにこーどを @boardname@ におくると、はーとがてんめつするよ！ 

## {すてっぷ 5}

もっとすすもう - ``||basic:show leds||`` ぶろっくをふやして、もっとながいあにめーしょんをつくってみよう！ @boardname@ のらいとのしくみは [このどうが](https://youtu.be/qqBmvHD5bCw) でまなべるよ。

```template
basic.forever(function() {})
```