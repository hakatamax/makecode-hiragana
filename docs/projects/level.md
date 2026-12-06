# すいへいうつわ

## すいへいに なっている？ @unplugged

@boardname@ を すいへいきとして つかって、てーぶるが たいらか しらべよう！

![すいへいきの え](/static/mb/projects/level.png)


## {すてっぷ 1}

へんすう ``||variables:x||`` を つくって、``||input:acceleration x||`` の あたいを
``||basic:forever||`` るーぷの なかに ほぞん しよう。

```blocks
basic.forever(function() {
    // @highlight
    let x = input.acceleration(Dimension.X);
})
```

## {すてっぷ 2}

もう 1つ へんすう ``||variables:y||`` を つくって、``||input:acceleration y||`` の あたいを ほぞん しよう。

```blocks
basic.forever(function() {
    let x = input.acceleration(Dimension.X);
    // @highlight
    let y = input.acceleration(Dimension.Y);
})
```

## {すてっぷ 3}

``||variables:x||`` の ``||Math:absolute value||`` が ``32`` ``||logic:greater than||`` かを ``||logic:if||`` で しらべる こーどを たそう。 
ほんとうなら、@boardname@ が たいらで ない ことを つたえるために ``||basic:show an icon||`` を ひょうじして、``||logic:else||`` の ときは いまは なにも ひょうじ しない。

```blocks
basic.forever(function() {
    let x = input.acceleration(Dimension.X);
    let y = input.acceleration(Dimension.Y);
    if (Math.abs(x) > 32) {
        // @highlight
        basic.showIcon(IconNames.Sad)        
    } else {

    }
})
```

## {すてっぷ 4}

``||variables:y||`` の ``||Math:absolute value||`` が ``32`` ``||logic:greater than||`` かを しらべる ``||logic:else if||`` を たそう。 
ほんとうなら、@boardname@ が たいらで ない ことを つたえる ``||basic:show an icon||`` を ひょうじする。

```blocks
basic.forever(function() {
    let x = input.acceleration(Dimension.X);
    let y = input.acceleration(Dimension.Y);
    if (Math.abs(x) > 32) {
        basic.showIcon(IconNames.Sad)        
    } else if (Math.abs(y) > 32) {
        // @highlight
        basic.showIcon(IconNames.Angry)        
    } else {

    }
})
```

## {すてっぷ 5}

``||logic:else||`` の したの こーどは、かそくど ``x`` と ``y`` の りょうほうが ちいさい ときに うごくよ。これは、@boardname@ が たいらに おかれて いるときに おこるよ。``||basic:show a happy image||`` を ひょうじ する こーどを たそう。

```blocks
basic.forever(function() {
    let x = input.acceleration(Dimension.X);
    let y = input.acceleration(Dimension.Y);
    if (Math.abs(x) > 32) {
        basic.showIcon(IconNames.Sad)        
    } else if (Math.abs(y) > 32) {
        basic.showIcon(IconNames.Angry)        
    } else {
        // @highlight
        basic.showIcon(IconNames.Happy)        
    }
})
```

## {すてっぷ 6}

@boardname@ が つながって いれば、``|Download|`` を くりっくして こーどを おくろう！
いえの てーぶるや かうんたー、まどぎわで ためして みよう！

```template
basic.forever(function() {})
```