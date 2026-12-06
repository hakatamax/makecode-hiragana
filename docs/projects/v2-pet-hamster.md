# ぺっとはむすたー

## {はじめに @unplugged}

![Pet hamster banner message](/static/mb/projects/pet-hamster.png)

## {さいらすの ねがお}

さいらすはとてもねむたがりのはむすたー。じつは、さいらすはほとんどいつもねている。

■ ``||basic:Basic||`` かてごりから ``||basic:show icon [ ]||`` をみつけて、``||basic:on start||`` こんてなのなかにはめよう。ねむっている ``-_-`` のかおをひょうじするようにせっていしよう。  
💡 ``show icon`` のどろっぷだうんめにゅーのせんたくしにかーそるをあわせると、それぞれのでざいんのなまえがみられるよ！

```blocks
//@highlight
basic.showIcon(IconNames.Asleep)
```

## {くすくすわらう さいらす}

さいらすのろごをおすと、くすぐったがるよ！

■ ``||input:Input||`` から ``||input:on logo [pressed]||`` こんてなをみつけて、わーくすぺーすにどらっぐしよう。  
■ ``||basic:Basic||`` にいって、**もう1つ** ``||basic:show icon [ ]||`` をとろう。からっぽの ``||input(noclick):on logo [pressed]||`` こんてなのなかにはめよう。あいこん（さいらすのかお）をうれしい ``:)`` にせっていしよう。

```blocks
//@highlight
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    //@highlight
    basic.showIcon(IconNames.Happy)
})
```

## {くすぐる おと}

■ ``||music:Music||`` かてごりから ``||music:play [melody jump up] [in background]||`` をとって、``||input(noclick):on logo [pressed]||`` こんてなの **いちばんした** についかしよう。さいせいのしかたを ``||music(noclick):[until done]||`` にかえよう。

```blocks
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showIcon(IconNames.Happy)
    //@highlight
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.JumpUp), music.PlaybackMode.UntilDone)
})
```

## {めまいの さいらす}

さいらすはふられるといつも、かなしくなる 🙁

■ ``||input:Input||`` から ``||input:on [shake]||`` をみつけて、わーくすぺーすにどらっぐしよう。  
■ ``||basic:Basic||`` かてごりから ``||basic:show icon [ ]||`` をとって、**あたらしい** ``||input(noclick):on [shake]||`` こんてなのなかにはめよう。あいこん（さいらすのかお）をかなしい ``:(`` にせっていしよう。

```blocks
//@highlight
input.onGesture(Gesture.Shake, function () {
    //@highlight
    basic.showIcon(IconNames.Sad)
})
```

## {めまいの おと}

■ ``||music:Music||`` かてごりから ``||music:play [melody dadadum] [in background]||`` ぶろっくをみつけて、``||input(noclick):on [shake]||`` こんてなの **いちばんした** についかしよう。さいせいのしかたを ``||music(noclick):[until done]||`` にかえよう。
■ **どろっぷだうん** をくりっくして、さいらすがかなしいおとをさいごまでならすようにせっていしよう。

```blocks
input.onGesture(Gesture.Shake, function () {
    basic.showIcon(IconNames.Sad)
    //@highlight
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.Wawawawaa), music.PlaybackMode.UntilDone)
})
```

## {さいらすの いつものかお その1}

ふられたりくすぐられたりしたのち、さいらすがいつもねむりにもどるようにしよう。

■ わーくすぺーすの ``||basic(noclick):show icon[-_-]||`` ぶろっく（``||basic(noclick):on start||`` こんてなのなかにある）をみぎくりっくして、**ふくせい** をえらぼう。  
■ こぴーしたぶろっくを、``||input(noclick):on [shake]||`` こんてなの **いちばんした** にはめよう。

```blocks
input.onGesture(Gesture.Shake, function () {
    basic.showIcon(IconNames.Sad)
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.Wawawawaa), music.PlaybackMode.UntilDone)
    //@highlight
    basic.showIcon(IconNames.Asleep)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showIcon(IconNames.Happy)
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.JumpUp), music.PlaybackMode.UntilDone)
})
basic.showIcon(IconNames.Asleep)
```

## {さいらすの いつものかお その2}

■ ``||basic(noclick):show icon[-_-]||`` ぶろっくをもういちどふくせいして、こんどは ``||input(noclick):on logo [pressed]||`` こんてなの **いちばんした** にはめよう。

```blocks
input.onGesture(Gesture.Shake, function () {
    basic.showIcon(IconNames.Sad)
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.Wawawawaa), music.PlaybackMode.UntilDone)
    basic.showIcon(IconNames.Asleep)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showIcon(IconNames.Happy)
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.JumpUp), music.PlaybackMode.UntilDone)
    //@highlight
    basic.showIcon(IconNames.Asleep)
})
basic.showIcon(IconNames.Asleep)
```

## {しみゅれーたで てすと}

しみゅれーたをみて、すぴーかーがおんになっているかかくにんしよう 🔊

さいらすとあそんで、どうはんのうするかみてみよう 🐹  
**SHAKEぼたんをくりっく** してさいらすをふろう。  
**うえにあるきんのろごにふる** とさいらすをくすぐれるよ。

あたらしい @boardname@（うえに **ぴかぴかのきんのろご** があるもの）をもっていたら、このこーどをだうんろーどしてためしてみよう！

```blocks
input.onGesture(Gesture.Shake, function () {
    basic.showIcon(IconNames.Sad)
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.Wawawawaa), music.PlaybackMode.UntilDone)
    basic.showIcon(IconNames.Asleep)
})
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.showIcon(IconNames.Happy)
    music._playDefaultBackground(music.builtInPlayableMelody(Melodies.JumpUp), music.PlaybackMode.UntilDone)
    basic.showIcon(IconNames.Asleep)
})
basic.showIcon(IconNames.Asleep)
```

```validation.global
# BlocksExistValidator
```

```template
//
```