# じゅんびと てじゅん

## じゅんび

**1.** じっけんをけいかくし、せっけいする。<br/>
**2.** ぴん **0** とせっちぴんのせつぞくで、わいやーを micro:bit につなぐ。ぴん **0** はでんちのぷらす ( + ) はじにつながる。**GND** はでんちのまいなす ( - ) はじにつながる。<br/>
**3.** でんあつけいででんちからでーたをさんぷるする。これにより、micro:bit のぷろぐらむを「こうせい」するほうほうがえられる。

![てすと でんちを micro:bitに つなぐ](/static/courses/ucp-science/electricity/battery-tester-connect.jpg)

### ~hint

3V ぴんをつかってでんあつがよまれると、せっちのよみとりはやく1020である。あなろぐでんあつのよみとりは、3ぼるとが1023のじょうげんにちかづくでじたるよみとりにへんかんされる。1.5ぼるとのよみとりは、あなろぐからでじたるにへんかんされるとき、micro:bit でやく512のよみとりをかえすはずである。わいやーがつながっていなければ、やく250のよみとりをあたえることがある。

### ~

よみとりをこのようにおもてにすることができる:

| でんあつ (でんあつけい) | | micro:bit のよみ (0-1023) |
|-|-|-|
| 0 | | 276 |
| 0 | | 286 |
| 1.27 | | 441 |
| 1.47 | | 509 |
| 1.00 | | 391 |
| 1.45 | | 506 |

**4.** でーたしゅうしゅうのぶんしょをけいかくし、せっけいする。<br/>
**5.** micro:bit をぷろぐらむする。<br/>
**6.** でんちが micro:bit につながると、ぼたん **A** がよみとりをあたえる。ぼたん **B** は、ぴん **0** のでじたるよみとりからへんかんされたみりぼるとでよみとりをあたえる。<br/>
**7.** ことなるでんちでじっけんする。よいでんちと、ふるいでんちもつかおう。<br/>
**8.** じっけんのはっけんとかんさつをほうこくする。

## こーど

このぷろじぇくとは、ふるいでんちのでんあつをよんで、それがよいでんちか、すてるひつようがあるかをみるために、micro:bit をつかう。

### MakeCode ぷろぐらみんぐ かんきょう

1. ぶらうざーで MakeCode micro:bit えでぃたーをひらこう: @homeurl@。
2. または、[Windows 10 MakeCode](https://www.microsoft.com/store/apps/9PJC7SV48LCX) あぷりをだうんろーどしてつかおう。

### さいしょだけ いべんと

1. ぷろじぇくとに “Battery Tester” となまえをつけよう。
2. ``||basic:on start||`` いべんとは、micro:bit のたいとるともくてきをすべておおもじでひょうじします。`"BATTERY TESTER"`。てきすとは ``||basic:show string||`` ぶろっくにいれられます (たいとるは ``||basic:on start||`` いべんとにいれられるので、micro:bit がきどうしたときに、それがなにをするようぷろぐらむされているかがひょうじされます。LED ひょうじでひょうじされるときによみやすいため、すべておおもじでかかれています)。

```blocks
basic.showString("BATTERY TESTER");
```

### ぼたん A が おされたとき いべんと

1. “on button “A” pressed いべんとは、GND とぴん0のまのでんあつをよんで、micro:bit の LED ひょうじにひょうじするのにつかわれる。
2. micro:bit はそののち、2びょうかんいちじていしする。

```blocks
input.onButtonPressed(Button.A, () => {
    basic.showNumber(pins.analogReadPin(AnalogPin.P0))
    basic.pause(2000)
})
```

### ぼたん B が おされたとき いべんと

1. ぼたん **B** がおされたときのこーどは、でんちのでんあつのへんかんされたあたいをみりぼるとでかえすようせっけいされている (1.5ぼると = 1500みりぼると)。
2. さいしょのぶんのはじまりで、へんすう ``reading`` がつくられ、ぴん **0** のあなろぐよみとりからのよみとりのあたいがあたえられる。``reading`` へんすうはそののち、1000ばいされて340でわられ、``voltage`` にほぞんされる。
3. 3ぼるとがやく1023のよみとりをあたえるなら、1ぼるとはやく340をよむはずである (340 = 1024 / 3)。このひりつをつかい、かずに1000をかけると、かずをみりぼるとにへんかんできるはずである (micro:bit はせいすうのけいさんしかしないので、でんあつは340でわるまえに1000ばいされる)。

```block
input.onButtonPressed(Button.B, () => {
   let reading = pins.analogReadPin(AnalogPin.P0)
   let voltage = reading * 1000 / 340
   basic.showNumber(voltage)
})
```

#### JavaScriptに いく

4. ぶろっくかんきょうでさぎょうするかわりに JavaScript にきりかえると、けいさんがしやすくなります。JavaScript でけいさんができたら、ぶろっくにもどすことができます。 
5. さいごのぎょう、へんかんされたみりぼるとのあたいを LED ひょうじにひょうじします。

```typescript
// Convert analog reading to millivolts
input.onButtonPressed(Button.B, () => {
   let reading = pins.analogReadPin(AnalogPin.P0)
   let voltage = reading * 1000 / 340
   basic.showNumber(voltage)
})
```

## はってん

### でんちの じょうたいを たす

``A+B`` ぼたんをおして、いくつかのじょうけんをかくにんし、でんちのじょうたいをひょうじするじっけんをじゅんびしよう。あるごりずむはしたにしめされている:

```
if (condition 1)
    action “good”
else if (condition 2)
    action “weak”
else
    action “poor”
```

### どうせんの なかを じしゃくを うごかす

どうせんのるーぷをつかってじっけんをじゅんびし、るーぷのなかでじしゃくをうごかしてでんきがせいせいされるのを micro:bit がけんしゅつできるかみよう。

## でーた しゅうしゅう

てすとしたかくでんちをきろくして、どのでんちがよくて、どのでんちをしょぶんするひつようがあるかをきめよう。

## ~button /courses/ucp-science/electricity/resources
つぎ: しりょう
## ~

<br/>
Adapted from "[Electricity - Battery Tester](https://drive.google.com/open?id=15Xry9jFsIzHHG7RpaIomLodl9pBjTiKDvtjkd227b7Y)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
