# なふだ

## micro:bitを でじたるなふだに しよう @unplugged

じぶんのなまえを 💡 らいと 💡 でみてみよう！ micro:bitにぷろぐらむして、なまえをがめんにながそう。

![Name scrolling on the LEDs](/static/mb/projects/name-tag/name-tag.gif)

## {すてっぷ 1}

つーるぼっくすの ``||basic:Basic||`` かてごりをくりっくしよう。 
``||basic:show string||`` ぶろっくを ``||basic:forever||`` ぶろっくのなかにどらっぐしよう。 
それから ``||basic:show string||`` ぶろっくのもじを "Hello!" からじぶんのなまえにかえよう。

```blocks
basic.forever(function() {
    basic.showString("My Name");
})
```

## {すてっぷ 2}

がめんの @boardname@ しみゅれーたをみてみよう。なまえがながれているかな？ ⭐ よくできました！ ⭐ micro:bitがでじたるなふだになったね！

## {すてっぷ 3}

@boardname@ のきかいをもっていたら、こんぴゅーたにつないで ``|Download|`` ぼたんをくりっくしよう。あんないのとうりにこーどを @boardname@ におくると、なまえがらいとであらわれるよ！ 

## {すてっぷ 4}

もっとすすもう - ``||basic:show string||`` ぶろっくをふやして、おはなしをつくってみよう！ @boardname@ のらいとのしくみは [このどうが](https://youtu.be/qqBmvHD5bCw) でまなべるよ。

```template
basic.forever(function() {})
```