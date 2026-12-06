# がいよう

## かがくの かんがえ

### おんどと きこう

```sim
basic.forever(() => {
led.plotBarGraph(
	input.temperature(), 50
	)
})
```

ねつがぶったいにながれこむと、そのねつえねるぎーはふえ、おんどもあがる。おんどのじょうしょうりょうは、3つのことにいぞんする:

1. くわえられたねつのりょう
2. ぶったいのおおきさ
3. ぶったいがつくられているざいりょう

ねつえねるぎーとおんどはみっせつにかんけいしている。りょうほうとも、えねるぎーとしてのぶっしつのうごくりゅうしのりょうをはんえいする。しかし、おんどはそのえねるぎーのへいきんのしゃくどであり、ねつえねるぎーはしすてむのなかのそうえねるぎーである。これは、おんどがひくいぶっしつは、おんどがたかいぶっしつよりねつえねるぎーがすくないといういみか? かならずしもそうではない ([ck12.org - ねつえねるぎー](https://www.ck12.org/book/CK-12-Physical-Science-Concepts-For-Middle-School/section/5.10/))...様々な過程が、地球全体の地球の温度を和らげるために働く。大気循環は、暖かい空気を極へ、冷たい極の空気を赤道へ運ぶ。地球の大気が動かなければ、温度差はもっと大きくなるだろう ([ck12.org - きこうへのたいきじゅんかんのえいきょう](https://www.ck12.org/book/CK-12-Earth-Science-Concepts-For-Middle-School/section/8.18/))。

## ぷろじぇくとの もくひょう

せいとに、MakeCode のぶろっくぷろぐらみんぐと、そのせんさーつきの micro:bit をつかって、こーでぃんぐ、おんどでーたのしゅうしゅう、でーたぶんせき、けっかのほうこくのじっせかいのけいけんをあたえよう。

## まえもっての ちしき

せいとは、ぶろっくしきぷろぐらみんぐをつかってこーどするほうほうと、MakeCode をつかって micro:bit にぷろぐらむをだうんろーどするほうほうのきほんちしきをもっているひつようがあります。 

## せいとの せいか

せいとはつぎをおこないます:

* micro:bit と、そのうえのおんどせんさーをつかってでーたをあつめるじっけんをつくる。 
* ことなるかんきょうのおんどをかんさつすることなるじっけんをじゅんびする。
* micro:bit のむせんをこえてえんかくででーたをあつめるよう micro:bit をこーどする。
* あつめたでーたをぶんせきする。

## ひつような ざいりょう

* でんちがつながった micro:bit 2つ
* ながめの USB micro:bit けーぶる
* でーたぶんせきのためのひょうけいさんそふとと、はっけんをほうこくするためのわーぷろそふと

## ~button /courses/ucp-science/temperature/setup-procedure
つぎ: じゅんびとてじゅん
## ~

<br/>
Adapted from "[Temperature Data](https://drive.google.com/open?id=1X6FeANka2qcMC2ZFQgSSxEoHxsQc--6a0Pk9xxMOwE8)" by [C Lyman](http://utahcoding.org) [![CC BY-NC-SA](https://licensebuttons.net/l/by-nc-sa/4.0/80x15.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)