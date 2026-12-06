# にこにこぼたん

## micro:bitの えもじを つくろう！ @unplugged

@boardname@ のぼたんをぷろぐらむして、うれしいかお 😀 とかなしいかお 🙁 をだそう

![Pressing the A and B buttons](/static/mb/projects/smiley-buttons/sim.gif)

## {すてっぷ 1}

ぼたん **A** をおしたら、うれしいかおをだしてみよう。  
つーるぼっくすの ``||basic:Basic||`` かてごりをくりっくしよう。``||basic:show icon||`` ぶろっくを ``||input:on button A pressed||`` ぶろっくのなかにどらっぐしよう。  
``||basic:show icon||`` ぶろっくのはーとのあいこんをくりっくしてめにゅーをひらき、うれしいかおのあいこんをえらぼう。

```blocks
input.onButtonPressed(Button.A, function() { 
    basic.showIcon(IconNames.Happy)
})
```

## {すてっぷ 2}

がめんの @boardname@ しみゅれーたで **A** ぼたんをおしてみよう。うれしいかおがみえるかな？ ⭐ よくできました！ ⭐

## {すてっぷ 3}

こんどはぼたん **B** をおしたら、かなしいかおをだしてみよう。  
つーるぼっくすの ``||input:Input||`` かてごりをくりっくしよう。 
もう1つ ``||input:on button A pressed||`` ぶろっくをこーどをかくばしょにどらっぐしよう（おくばしょはどこでもいいよ）。 
**A** ぼたんのどろっぷだうんめにゅーをくりっくして、**B** をえらぼう。

```blocks
input.onButtonPressed(Button.B, function() {})
```

## {すてっぷ 4}

``||basic:Basic||`` かてごりから、もう1つ ``||basic:show icon||`` ぶろっくを ``||input:on button B pressed||`` ぶろっくのなかにどらっぐしよう。 
この ``||basic:show icon||`` ぶろっくのはーとのあいこんをくりっくして、めにゅーをひらこう。 
かなしいかおのあいこんをえらぼう。

```blocks
input.onButtonPressed(Button.B, function() {
    basic.showIcon(IconNames.Sad)
})
```
## {すてっぷ 5}

がめんの @boardname@ しみゅれーたで **B** ぼたんをおしてみよう。かなしいかおがみえるかな？ ⭐ よくできました！ ⭐

## {すてっぷ 6}

@boardname@ のきかいをもっていたら、こんぴゅーたにつないで ``|Download|`` ぼたんをくりっくしよう。あんないのとうりにこーどを @boardname@ におくろう。micro:bitの **A** ぼたんと **B** ぼたんをおして、うれしい 😀 かおとかなしい 🙁 かおのえもじをみてみよう！

## {すてっぷ 7}

もっとすすもう - **A** と **B** のぼたんをいっしょにおしたときにでる、ひみつのえもじをついかしてみよう！ 
@boardname@ のぼたんのしくみは [このどうが](https://youtu.be/t_Qujjd_38o) でまなべるよ。

```template
input.onButtonPressed(Button.A, function() {})
```