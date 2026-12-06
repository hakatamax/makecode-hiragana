# かうんとだうん

## {はじめに @unplugged}

🎇3...🎇2...🎇1...  
🎆GO!🎆

おとのでるあたらしい @boardname@ をつかって、おんがくのかうんとだうんをつくろう！

![Countdown banner message](/static/mb/projects/countdown.png)

## {るーぷの じゅんび}

まず [__*forるーぷ*__](#forLoop "いんでっくすをつかって、きめられたかいすうだけこーどをくりかえす") をつかって、おなじおとを3かいならすことからはじめよう。

■ つーるぼっくすの ``||loops:Loops||`` かてごりから ``||loops:for [index] from 0 to [4]||`` るーぷをみつけて、``||basic(noclick):on start||`` こんてなについかしよう。  
■ るーぷが ``0`` から **``2``** までかぞえるようにかえよう。  
💡 つまりるーぷは0-1-2とかぞえるけれど、ほんとうは3-2-1とかぞえたいよね。これはあとでかんがえよう！

```blocks
// @highlight
for (let index = 0; index <= 2; index++) {
	
}
```

## {おんがくを ならす}

■ ``||music:Music||`` から ``||music:play tone [Middle C] for [1 beat] [until done]||`` をとって、からっぽの ``for`` るーぷのなかにはめよう。  
💡 しみゅれーたがおんがくをならしはじめるかもしれない。きになるときはおとをけしてもいいよ。  
■ 1びーとはすこしながいよね。**どろっぷだうん** をつかって、おとが ``||music(noclick):1/4 beat||`` のながさでなるようにせっていしよう。

```blocks
for (let index = 0; index <= 2; index++) {
    // @highlight
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)
}
```

## {かずを みせる}

おとといっしょに、かうんとだうんも **ひょうじ** したいよね。

■ ``||basic:Basic||`` から ``||basic:show number [0]||`` をみつけて、``for`` るーぷの **いちばんした** にはめよう。  
■ ``||loops(noclick):for [index] from 0 to [2]||`` るーぷのじょうけんから、**あかい** ``||variables(noclick):index||`` へんすうをくりっくしてひきだそう。  
■ ひきだした ``||variables(noclick):index||`` をつかって、``||basic(noclick):show number [0]||`` の ``0`` と **いれかえよう**。

```blocks
for (let index = 0; index <= 2; index++) {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)
    // @highlight
    basic.showNumber(index)
}
```

## {かずを ぎゃくに する}

しみゅれーたをみると、@boardname@ が0-1-2とてんめつしているのにきづくよね。ほんとうは3-2-1といわせたい！ それをかえるこつをまなぼう。

■ ``||math:Math||`` かてごりから ``||math:[0] - [0]||`` をはめて、``||basic(noclick):show number [index]||`` ぶろっくの ``||variables(noclick):index||`` と **いれかえよう**。  
💡 わーくすぺーすにはいいろになった ``index`` へんすうがあるはずだよ。つぎのすてっぷでつかうよ。  
■ はいいろになった ``||variables(noclick):index||`` へんすうをひろって、``||math:[0] - [0]||`` えんざんの **みぎがわ** にはめよう。  
💡 ``||variables(noclick):index||`` がみつからない？ ``||basic(noclick):on start||`` こんてなをうごかして、``||variables(noclick):index||`` がうしろにかくれていないかみてみよう！  
■ ``||math(noclick):[0]-[index]||`` えんざんの **ひだりがわ** を **``3``** にせっていしよう。  
💡 なぜこれでうまくいくのかな？ るーぷするたびに ``index`` へんすうは1ずつおおきくなって、@boardname@ は 3-0 = **3** ➡️ 3-1 = **2** ➡️ 3-2 = **1** とだすからだよ！

```blocks
for (let index = 0; index <= 2; index++) {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)
    // @highlight
    basic.showNumber(3 - index)
}
```

## {「GO!」を みせる}

■ ``||basic:Basic||`` から ``||basic:show string ["Hello!"]||`` をとって、``||basic(noclick):on start||`` こんてなの **いちばんした** にはめよう。  
■ ``Hello!`` を ``GO!`` ということばにおきかえよう

```blocks
for (let index = 0; index <= 2; index++) {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)
    basic.showNumber(3 - index)
}
// @highlight
basic.showString("GO!")
```

## {「GO!」の おとを たす}

■ ``||music:Music||`` かてごりから ``||music:play tone [Middle C] for [1 beat] [until done]||`` をとって、``||basic(noclick):show string ["GO!"]||`` ぶろっくの **うえ** で、``||loops(noclick):for||`` るーぷの **した** におこう。  
💡 こうすると @boardname@ がおとをならしながら ``GO!`` をどうじにみせられるよ。  
■ ``||music(noclick):tone||`` を ``Middle G`` にせっていしよう。  
💡 ``Middle G`` はおとのたかさ ``392`` のことでもあるよ。

```blocks
for (let index = 0; index <= 2; index++) {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)
    basic.showNumber(3 - index)
}
// @highlight
music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
basic.showString("GO!")
```

## {しみゅれーたで てすと}

すぴーかーがおんになっているかかくにんして、しみゅれーたをみてみよう！  

おとのでる @boardname@（うえに **ぴかぴかのきんのろご** があるもの）をもっていたら、そとのすぴーかーをつなぐひつようはないよ - このこーどをだうんろーどしてためしてみよう！

```blocks
for (let index = 0; index <= 2; index++) {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Quarter)), music.PlaybackMode.UntilDone)
    basic.showNumber(3 - index)
}
music.play(music.tonePlayable(392, music.beat(BeatFraction.Whole)), music.PlaybackMode.UntilDone)
basic.showString("GO!")
```

```validation.global
# BlocksExistValidator
```

```template
//
```