# じゅんびと てじゅん

## じゅんび

1. このぷろじぇくとのこーでぃんぐには、いくつかのてじゅんがふくまれる。 
2. ``||basic:on start||`` ぶろっくは、ぷろじぇくとのたいとるをひょうじする。また、ぷろじぇくとでつかわれるへんすうをせんげんする。**A** と **B** のぼたんは、そのぼたんにかんれんするとくちょうのかずに1をくわえるようぷろぐらむされている。 
3. **A** と **B** のぼたんは、さいしょのとくちょうのなまえとかずをひょうじするようぷろぐらむされている。それから2ばんめのとくちょうのなまえとそのかず。さいごに、りょうほうのぼたんでかぞえられたごうけいかずがひょうじされる。 
4. ``||input:on shake||`` いべんとは、でーたをけしてやりなおすようぷろぐらむできる。

### ~ hint

#### しゅうだんの とくちょう じっけんの れい

しゅうだんのとくちょうじっけんのおこないほうについてのびでおをみよう。

https://youtu.be/NNZEMiJHY2o

### ~

## こーど

### MakeCode ぷろぐらみんぐ かんきょう

1. ぶらうざーで MakeCode micro:bit えでぃたーをひらこう: @homeurl@。
2. または、[Windows 10 MakeCode](https://www.microsoft.com/store/apps/9PJC7SV48LCX) あぷりをだうんろーどしてつかおう。

### さいしょだけ いべんと

1. ぷろじぇくとに “Population Trait Counter” となまえをつけよう。
2. ``||basic:on start||`` いべんとは、microbit のたいとるともくてきをすべておおもじでひょうじします。“POPULATION TRAIT COUNTER”。てきすとは ``||basic:show string||`` ぶろっくにいれられます (たいとるは ``||basic:on start||`` いべんとにいれられるので、microbit がきどうしたときに、それがなにをするようぷろぐらむされているかがひょうじされます。LED ひょうじでひょうじされるときによみやすいため、すべておおもじでかかれています)。
3. ``||variables:Variables||`` つーるぼっくすから、``trait1``、``trait2``、``total`` というなまえのへんすうをつくろう。これらは、かぞえられたかくとくちょうをきろくするかうんたーとしてつかわれます。へんすうは、それらがなにをほぞんするかをしめすなまえがつけられます。へんすうはふつう、こもじやすうじをつかってなまえがつけられます。2ごのなまえのばあいは、ふつう、きゃめるけーすでなまえがつけられます (すぺーすはなく、2ばんめのたんごがはじまるところにおおもじがあります。れい: ``totalCount``、``randNumber`` など)
 
```blocks
let trait1 = 0
let trait2 = 0
let total = 0
basic.showString("POPULATION TRAIT COUNTER")
```

へんすうは、``||basic:on start||`` いべんとでせんげんされ、かいしち `0` がわりあてられる。

### ぼたん A が おされたとき いべんと

1. ``||input:on button A||`` がおされたいべんとは、ぼたんがおされるたびに ``trait1`` に `1` をくわえて、さいしょのとくちょうをかぞえるのにつかわれる。
2. ``||variables:change trait1 by 1||`` は、かずをふやすのにつかわれる。JavaScript では、これは ``trait1 += 1`` ぶんでおこなわれる。おなじけいさんをおこなうすうがくのぶんは ``trait1 = trait1 + 1`` かもしれない。これは、``trait1`` が ``trait1 + 1`` のげんざいのあたいからあたいをしゅとくするとよむことができる。
3. つぎのぎょう、``trait1`` のげんざいのあたいをひょうじするのにつかわれる。
 
```blocks
let trait1 = 0

// Add 1 to trait1
input.onButtonPressed(Button.A, () => {
    trait1 += 1
    basic.showNumber(trait1)
})
```

### ぼたん B が おされたとき いべんと

1. ぼたん **B** がおされたときのこーどは、ぼたん **A** がおされたときとおなじだが、``trait2`` のかずをたもつのにつかわれるてんがちがう。
 
```blocks
let trait2 = 0

// Add 1 to trait2
input.onButtonPressed(Button.B, () => {
    trait2 += 1
    basic.showNumber(trait2)
})
```

### ぼたん A+B が おされたとき いべんと

1. ``A+B`` ``||input:on button pressed||`` いべんとは、かくとくちょうのなまえとかずと、LED がめんにじょうほうをひょうじしていったかんさつのごうけいをひょうじするのにつかわれる。
2. ぼたんがおされたとき、まず ``trait1`` と ``trait2`` がくわえられてごうけいかずがえられる。このけいさんは total = ``trait1`` + ``trait2`` のようにみえる (こんぴゅーたーぷろぐらむでけいさんがおこなわれるとき、こたえはつねに “=” きごうのひだりがわにかかれ、けいさんはきごうのみぎがわでおこなわれる。“=” きごうはいっぱんに「ひとしい」ではなく「そこからあたいをしゅとくする」とよまれる。“==” はふつう、ひとしいひかくえんざんしとしてつかわれる)。 
3. けいさんののちに、さいしょのとくちょうのなまえがひょうじされ、つづいてそのあたいがひょうじされる。
4. 2ばんめのとくちょうについても、つぎの2おこのこーどでおなじことがおこなわれる。
5. さいごの2ぎょう、らべる `"TOTAL"` とそのけいさんされたあたいをひょうじする。 
 
```blocks
let trait1 = 0
let trait2 = 0
let total = 0
// Display counted traits and total total up the
// traits for a total
input.onButtonPressed(Button.AB, () => {
    total += trait1 + trait2
    basic.showString("TRAIT 1")
    basic.showNumber(trait1)
    basic.showString(" TRAIT 2")
    basic.showNumber(trait2)
    basic.showString(" TOTAL")
    basic.showNumber(total)
})
```

### ゆさぶったとき いべんと

1. ``||basic:on shake||`` いべんとは、「えっち・あ・すけっち」をじょうげさかさまにしてふってえをけすときのように、すべてのへんすうのあたいをけすのにつかわれる (かそくどせんさーは、@boardname@ がふられたときをけんしゅつできる)。
2. これは、かくへんすうのあたいを `0` にもどすことでおこなわれる。 
 
```blocks
let trait1 = 0
let trait2 = 0
let total = 0
// Erase count and total
input.onGesture(Gesture.Shake, () => {
    trait1 = 0
    trait2 = 0
    total = 0
})
```

### ~hint

#### けいこく

このてじゅんは、@boardname@ がかぞえるまにあまりにふられると、もんだいになるかもしれない。

### ~

## はってん

このぷろじぇくとは、2つのことなるちーむのすこあをきろくするためにかんたんにしゅうせいできる。かうんたーがつかえるほかのかんがえには、どのようなものがおもいうかぶか?

## ~button /courses/ucp-science/population/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Population Trait Data Counter](https://drive.google.com/open?id=1CC5uhIoZK4Q67vU5Ldwna6GEeZYXNDYzgO8BUUjPuwI)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)