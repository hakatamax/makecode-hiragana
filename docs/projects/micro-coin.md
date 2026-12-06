# まいくろこいん

## ~ avatar

BitCoin や あたらしい あんごうつうかの はなしを きいたこと ある？そう、micro:bit には **micro:coin** が あるよ！

## ~

![CoinBankの micro:coin](/static/mb/projects/micro-coin/coinbank.png)

## @boardname@は どうやって こいんを つくるの？


かく @boardname@ には **ぶろっくちぇーん** が はいっている。これは **ぶろっく** (このばあいは、ぷろぐらむの ぶろっくではなく じょうほうの かたまり) の つらなりで、こうかいされていて へんこうできない。かく ぶろっくは **こいん** を あらわす。こいんを つくる かていは _まいにんぐ_ と よばれる。あたらしい こいんを まいにんぐするには、ゆーざーは 
@boardname@ を ふって、うんが よければ、その こいんが あたらしい ぶろっくとして ちぇーんに ついかされる！ 
ぶろっくが ついかされると、それは ほかの @boardname@ に ほうそうされる (ぶろっくちぇーんは こうかいされていて へんこうできないので、きょうゆうしても だいじょうぶだ)。ほかの @boardname@ は ぶろっくを うけとり、とりひきを かくにんして、ひつように おうじて じぶんの ぶろっくちぇーんを こうしんする。

## こいん、ぶろっく、ちぇーん

_ぶろっくちぇーん_ は、BitCoin のような あんごうつうかの とりひきを きろくする _ぶろっく_ の りすとだ。ぶろっくには、それが つくられた (まいにんぐされた) じこくや、だれが まいにんぐしたか などの じょうほうが ふくまれることが ある。ぶろっくの いちばん たいせつな ぶぶんは _はっしゅ_ だ。これは、ぶろっくりすとの さいごの ぶろっくの じょうほうと、その まえの ぶろっくの はっしゅばんごうを くみあわせて つくられる とくべつな すうじだ。あたらしい ぶろっくには、こんかいの とりひきの じょうほうと この あたらしい はっしゅばんごうが いる。あたらしい ぶろっくは まえの ぶろっくの りすとに ついかされる。そして この りすとは あんごうつうかの ねっとわーくに そうしんされる。はっしゅを かいざんしたり ぎぞうしたりするのは とても むずかしく (ほとんど ふかのうで)、その おかげで ぶろっくちぇーんを こうかいして おくることが できる。

## まいにんぐを はじめよう

``A`` を おすと、ちぇーんに ついかした ぶろっくの かずが ひょうじされる。それが すこあだ。
``B`` を おすと、ちぇーんの ながさが ひょうじされる。

まいにんぐを たのしんで！

### ~ hint

#### こいんを まもろう

こいんを あんぜんに たもとう。こいんを ほかんする [@boardname@ wallet](/projects/wallet) を じぶんで つくろう！

### ~

## こーど

こーどは [radio-blockchain](https://makecode.microbit.org/pkg/microsoft/pxt-radio-blockchain) かくちょうきのうの ぶろっくを つかっている。こーどを へんしゅうする まえに、この かくちょうきのうを ついかしよう:

1. **じょうきゅうしゃむけ** を くりっくし、つぎに **かくちょうきのう** を くりっくする
2. **blockchain** を けんさくして、**radio-blockchain** を ついかする

```blocks
// shaking is mining...
input.onGesture(Gesture.Shake, function () {
    led.stopAnimation()
    basic.clearScreen()
    basic.pause(200) // display a short pause
    if (randint(0, 2) == 0) { // 30% chances to add a transaction
        // we found a coin!!!
        blockchain.addBlock(1);
        basic.showIcon(IconNames.Diamond);
    } else {
        // missed!
        basic.showIcon(IconNames.Asleep);
    }
})

// show my coins
input.onButtonPressed(Button.A, function () {
    led.stopAnimation()
    let coins = blockchain.valuesFrom(blockchain.id()).length;
    basic.showNumber(coins);
    basic.showString("COINS");
})

// show the block chain size
input.onButtonPressed(Button.B, function () {
    led.stopAnimation()
    basic.showNumber(blockchain.length());
    basic.showString("BLOCKS");
})

// instructions on how to play
basic.showString("A=COINS B=CHAIN SHAKE=MINE")
```

## ぶろっくちぇーんの こーどは どう うごくの？

[radio-blockchain](https://makecode.microbit.org/pkg/microsoft/pxt-radio-blockchain) ぱっけーじは、むせんを つかって @boardname@ の かんで ぶろっくを そうしんする。この ぱっけーじが どう うごくかは、https://github.com/microsoft/pxt-radio-blockchain. にある JavaScript そーすを よむと わかる。ぶろっくちぇーんの こーどに すぐ いくには、この ふぁいるを みよう:

[main.ts](https://github.com/Microsoft/pxt-radio-blockchain/blob/master/main.ts) - ぶろっくちぇーんの かんぜんな JavaScript そーすが ふくまれている。よく よんでみよう！

## さんこう

* ["A blockchain in 200 lines of code"](https://medium.com/@lhartikk/a-blockchain-in-200-lines-of-code-963cc1cc0e54). _medium.com_.
* ["Let’s Build the Tiniest Blockchain"](https://medium.com/crypto-currently/lets-build-the-tiniest-blockchain-e70965a248b). _medium.com_.
* ["How does the blockchain work?"](https://medium.com/@micheledaliessi/how-does-the-blockchain-work-98c8cd01d2ae). _medium.com_.

```package
radio
radio-blockchain=github:Microsoft/pxt-radio-blockchain#v0.1.4
```
