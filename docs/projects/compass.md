# こんぱす

## {はじめに @unplugged}

この ちゅーとりあるでは、@boardname@ が どの むきを むいて いるかを ひょうじ する ぷろぐらむの つくりかたを しめすよ。さあ、はじめよう！

![こんぱすの いらすと](/static/mb/projects/a5-compass.png)

## {すてっぷ 1}

まず、``||basic:forever||`` るーぷの なかで、@boardname@ の ``||input:compass heading||`` を ``||variables:degrees||`` と いう へんすうに ほぞん しよう。

```blocks
basic.forever(function() {
    let degrees = input.compassHeading()
})
```

## {すてっぷ 2}

``||logic:If||`` ``||variables:degrees||`` が `45` ``||logic:less than||`` なら、 
こんぱすの むきは だいたい **きた** を むいて いるよ。@boardname@ に `N` を ``||basic:Show||`` しよう。

```blocks
basic.forever(function() {
    let degrees = input.compassHeading()
    if (degrees < 45) {
        basic.showString("N")
    }
})
```

## {すてっぷ 3}

``||logic:If||`` ``||variables:degrees||`` が `135` より ちいさい なら、@boardname@ は だいたい **ひがし** を むいて いるよ。@boardname@ に `E` を ``||basic:Show||`` しよう。

```blocks
basic.forever(function() {
    let degrees = input.compassHeading()
    if (degrees < 45) {
        basic.showString("N")
    }
    else if (degrees < 135) {
        basic.showString("E")
    }
})
```

## {すてっぷ 4}

しみゅれーたに いって、@boardname@ の ろごを かいてんさせて、こんぱすの むきの へんかを まねて みよう。

## {すてっぷ 5}

``||logic:If||`` ``||variables:degrees||`` が `225` より ちいさい なら、@boardname@ は だいたい **みなみ** を むいて いるよ。@boardname@ に `S` を ``||basic:Show||`` しよう。

```blocks
basic.forever(function() {
    let degrees = input.compassHeading()
    if (degrees < 45) {
        basic.showString("N")
    }
    else if (degrees < 135) {
        basic.showString("E")
    }
    else if (degrees < 225) {
        basic.showString("S")
    }
})
```

## {すてっぷ 6}

``||logic:If||`` ``||variables:degrees||`` が `315` より ちいさい なら、@boardname@ は だいたい **にし** を むいて いるよ。@boardname@ に `W` を ``||basic:Show||`` しよう。

```blocks
basic.forever(function() {
    let degrees = input.compassHeading()
    if (degrees < 45) {
        basic.showString("N");
    }
    else if (degrees < 135) {
        basic.showString("E")
    } else if (degrees < 225) {
        basic.showString("S")
    } else if (degrees < 315) {
        basic.showString("W")
    }
})
```

## {すてっぷ 7}

``||logic:If||`` これらの じょうけんが どれも あてはまらなければ、@boardname@ は また **きた** を むいて いる はずだよ。@boardname@ に `N` を ひょうじ しよう。

```blocks
basic.forever(function() {
    let degrees = input.compassHeading()
    if (degrees < 45) {
        basic.showString("N");
    }
    else if (degrees < 135) {
        basic.showString("E");
    }
    else if (degrees < 225) {
        basic.showString("S");
    } 
    else if (degrees < 315) {
        basic.showString("W")
    } 
    else {
        basic.showString("N")
    }
})
```

## {すてっぷ 9 @unplugged}

@boardname@ が あれば、`|Download|` を くりっくして、がめんの しじに したがおう。こんぱすを ちょうせい するために、がめんの しじに したがう ひつようが あるよ。

https://youtu.be/IL5grHtz_MU
