# じゅんびと てじゅん

## じゅんび

1. じっけんをけいかくし、せっけいする。
2. でーたしゅうしゅうのぶんしょをけいかくし、せっけいする。
3. @boardname@ をぷろぐらむする。
4. ことなるでーたしゅうしゅうのばめんでじっけんする。
5. ぷろぐらむとぷろじぇくとにかいりょうをくわえる。

### ~ hint

#### つちの すいぶん じっけん びでお

しょくぶつのためのつちのすいぶんじっけんのおこないほうをみるために、このびでおをみよう。

https://youtu.be/n0WRQf11Pzo

### ~

## はいけい

このぷろじぇくとは、@boardname@ の2つのぴんをつかって、でんりゅうがつちをとおっていどうするときの、**3V** ぴんとぴん **0** のまのでんあつをはかる。わいやーやわにくちくりっぷは、@boardname@ につなぐのにつかわれる。つちのなかでは、くぎやおおきいわいやーがぷろーぶとしてつかわれる。つちのなかのすいぶんといっしょにえいようぶんがあると、でんりゅうがつちをとおっていどうできる。つちのすいぶんがおおいほど、はかられるでんあつはおおきくなる。ぬれたつちは、0 - 1024 のしゃくどでやく `1000` のよみとりをもつはずである。かわいたつちは、やく `250` のよみとりをあたえる。 

![つちの ぷろーぶを micro:bitの ぴんに つなぐ](/static/courses/ucp-science/soil-moisture/microbit-meter-connect.jpg)

@boardname@ には、あなろぐ・でじたるへんかんき (ADC) がある。これにより、micro:bit は、つちをとうしてでんちでんげん (3ぼると) からおくられるあなろぐでんあつをよむことができる。あたいをうけとると、それは0-1024のまのでじたるあたいにへんかんされる。これにより、ぷろぐらまーは、ひょうじにもどされるよみとりにもとづいてけつだんをくだすぷろぐらむをかくことができる。

## こーど

このぷろじぇくとは、つちのさんぷるをとうすことができるでんあつをつかってでーたをあつめるために、@boardname@ をつかう。

### さいしょだけ いべんとの こーど

1. [MakeCode](@homeurl@) をひらこう。
2. ぷろじぇくとのなまえを “Untitled” から "Soil Moisture Tester" にかえよう。
3. ひょうじもじれつぶろっくをかいしぶろっくのなかにおいて、たいとる ``"SOIL MOISTURE TESTER"`` をいんようふのなかにいれよう。 
4. しみゅれーたーのひょうじをかくにんしよう。

## ぼたん A がおされたときの こーど

1. ``||input:Input||`` つーるぼっくすから、``||input:on button "A" pressed||`` ぶろっくをこーどにくわえよう。 
2. ``||basic:Basic||`` つーるぼっくすから、``||basic:show number||`` ぶろっくをくわえよう。
3. ``||pins:Pins||`` つーるぼっくすから、``||analog read pin P0||`` ぶろっくを ``||basic:show number||`` ぶろっくのおわりにくわえよう。 
4. これにより、**A** ぼたんがおされたときにつちのすいぶんをてすとできます。
5. しみゅれーたーのひょうじをかくにんしよう。
6. ぷろじぇくとをだうんろーどして、**MICROBIT** どらいぶにこぴーしよう。
 
```blocks
// Soil Moisture Tester
basic.showString("SOIL MOISTURE TESTER")
// The analog read will return a value of the voltage
// between the 3v pin and the P0. Values will range
// from 0-1024.
input.onButtonPressed(Button.A, () => {
   basic.showNumber(pins.analogReadPin(AnalogPin.P0))
})
```

## ぷろじぇくとの てすと

1. わにくちくりっぷやわいやーをぴん **0** と **3V** につなごう。ぷろーぶをつくるために、くりっぷのもういっぽうのはじにくぎやふといわいやーをはさもう。
2. ぷろーぶをつちのなかにおいて、**A** ぼたんをおして、LED がめんのしゅつりょくをよもう。
3. ことなるつちをてすとして、よみとりをきろくしよう。
4. @boardname@ でうごくことをかくにんしよう。
5. えでぃたーうぃんどうのじょうぶにある **きょうゆう** ぼたんをくりっくして、ぷろじぇくとをきょうゆうしよう。
6. じっけんのはっけんをほうこくしよう。

### ~hint

#### つちの すいぶん ぷろじぇくと

このじっけんは、[つちのすいぶん](https://makecode.microbit.org/projects/soil-moisture) ぷろじぇくとからしゅうせいされたものである。

### ~

## でーた しゅうしゅう

いくつかのことなるしゅるいのつちとすいぶんりょうからでーたをあつめて、でーたしゅうしゅうしーとにきろくしよう。ひつようにおうじてじっけんとこーどにしゅうせいをくわえよう。じっけんのはっけんをきょうゆうするれぽーとをつくろう。

## はってん

### じょうけんつき はんのう

ぷろーぶからうけとったよみとりにもとづいてめっせーじをかえすじょうけんぶん。 

```
if (condition) then
    display (“WET”)
else if (second condition)
    display (“MOIST”)
    else
Display (“DRY”)
```

### かわいた つちの おと けいほう

つちがあるちてんよりかわいたらけいほうをならす (おんがくをさいせいする) こーどをくわえよう。micro:bit は、しょくぶつのいっったつちのはちのなかにおいておくことができる。1じかんに1かいくらいだけすいぶんをさんぷるし、かわいたときにけいほうをさいせいするようぷろぐらむできる。これにより、micro:bit のでんちをせつやくするたすけになる。

## ~button /courses/ucp-science/soil-moisture/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Soil Moisture Tester](https://drive.google.com/open?id=1Rv4oPoxrggbokczbroQUl-10py3_5fQjVxOvwHR_5I4)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
