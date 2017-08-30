[● Flat Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#flat-colors)   
[● Random Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#random-colors)  
[● Complementary Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#complementary-colors)  
[● Contrasting Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#contrasting-colors)  
[● Flattening Non-Flat Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#flattening-non-flat-colors)  
[● Gradient Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#gradient-colors)   
[● Hex Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#hex-colors)  
[● Lighter & Darker Colors](https://github.com/ViccAlexander/Chameleon/wiki/UIColor-Methods#lighter-and-darker-colors)

#### Flat Colors
Using a flat color is as easy as adding any other color in your app (if not easier). For example, to set a view's background property to a flat color with a dark shade, you simply have to do the following:

##### Normal Convention:

###### Objective-C
``` objective-c
self.view.backgroundColor = [UIColor flatGreenColorDark];
```
###### Swift
``` swift
view.backgroundColor = UIColor.flatGreenDark
```

##### Chameleon Shorthand:

###### Objective-C
``` objective-c
self.view.backgroundColor = FlatGreenDark;
```
###### Swift
``` swift
view.backgroundColor = FlatGreenDark()
```

Setting the color for a light shade is the same, except without adding the *Dark* suffix. (By default, all colors without a *Dark* suffix are light shades). For example:

##### Normal Convention:
###### Objective-C
``` objective-c
self.view.backgroundColor = [UIColor flatGreenColor];
```
###### Swift
``` swift
view.backgroundColor = UIColor.flatGreen
```

##### Chameleon Shorthand:

###### Objective-C
``` objective-c
self.view.backgroundColor = FlatGreen;
```
###### Swift
``` swift
view.backgroundColor = FlatGreen()
```

#### Random Colors
There are four ways to generate a random flat color. If you have no preference as to whether you want a light shade or a dark shade, you can do the following:

##### Normal Convention:
###### Objective-C
``` objective-c
self.view.backgroundColor = [UIColor randomFlatColor];
```
###### Swift
``` swift
view.backgroundColor = UIColor.randomFlat
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
self.view.backgroundColor = RandomFlatColor;
```

###### Swift
``` swift
view.backgroundColor = RandomFlatColor()
```

Otherwise, you can perform the following method call to specify whether it should return either a light or dark shade:

##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithRandomFlatColorOfShadeStyle:UIShadeStyleLight];
```

###### Swift
``` swift
UIColor(randomFlatColorOfShadeStyle:.Light)
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
RandomFlatColorWithShade(UIShadeStyleLight);
```
###### Swift
``` swift
RandomFlatColorWithShade(.Light)
```

**UIShadeStyles:**  
- `UIShadeStyleLight` (`UIShadeStyle.Light` in Swift)
- `UIShadeStyleDark` (`UIShadeStyle.Dark` in Swift)

##### Choosing A Random Color From a List of Colors ![New](http://i.imgur.com/BX3b9ES.png)

If you need to be a bit more selective and only display a random color from a set list of colors, you can use the following method:

##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithRandomColorInArray:@[FlatWhite, FlatRed, FlatBlue]];
```

###### Swift
``` swift
TBA
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
RandomFlatColorInArray(@[FlatWhite, FlatRed, FlatBlue]) 
```
###### Swift
``` swift
TBA
```

##### Choosing A Random Flat Color But Excluding A Few ![New](http://i.imgur.com/BX3b9ES.png)

Last but certainly not least, you can also choose form the list of random colors and exclude the ones you don't want. For example say you want to randomly select a flat color for a user's profile, but don't want to use any blacks, grays, or whites. You can simply do:

##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithRandomFlatColorExcludingColorsInArray:@[FlatBlack, FlatBlackDark, FlatGray, FlatGrayDark, FlatWhite, FlatWhiteDark]];
```

###### Swift
``` swift
TBA
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
RandomFlatColorExcluding(@[FlatBlack, FlatBlackDark, FlatGray, FlatGrayDark, FlatWhite, FlatWhiteDark]) 
```
###### Swift
``` swift
TBA
```

#### Complementary Colors
To generate a complementary color, perform the following method call, remembering to specify the color whose complement you want:

##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithComplementaryFlatColorOf:(UIColor *)someUIColor];
```

###### Swift
``` swift
UIColor(complementaryFlatColorOf:someUIColor)
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
ComplementaryFlatColorOf(color);
```

###### Swift
``` swift
ComplementaryFlatColorOf(color)
```

#### Contrasting Colors
The contrasting color feature returns either a dark color a light color depending on what the Chameleon algorithm believes is a better choice. You can specify whether the dark or light colors are flat: *`([UIColor flatWhiteColor]` & `[UIColor flatBlackColorDark]`)* or non-flat *(`[UIColor whiteColor]` & `[UIColor blackColor]`).*

If you're trying to set a `UILabel's textColor` property, make sure you provide the `UILabel's backgroundColor`. If your label has a clear `backgroundColor`, just provide the `backgroundColor` property of the object directly behind the `UILabel`.

Here's an example:

##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithContrastingBlackOrWhiteColorOn:(UIColor *)backgroundColor isFlat:(BOOL)flat];
```

###### Swift
``` swift
UIColor(contrastingBlackOrWhiteColorOn:UIColor!, isFlat:Bool)
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
ContrastColor(backgroundColor, isFlat);
```

###### Swift
``` swift
ContrastColor(backgroundColor, isFlat)
```

#### Flattening Non-Flat Colors
As mentioned previously, this feature is unique to Chameleon. While this feature is in its early stages of operation and can be improved, it is accurate in finding the nearest flat version of any color in the spectrum, and very simple to use:

##### Normal Convention:
###### Objective-C
``` objective-c
[(UIColor *)color flatten];
```

###### Swift
``` swift
UIColor.pink.flatten()
```

#### Gradient Colors
Using a gradient to color an object usually requires a couple of lines of code plus many more lines to superimpose smart contrasting text. Thankfully, Chameleon takes care of that for you. We've introduced a new way to have multicolored objects, and that's with gradients!

##### Gradient Styles
Chameleon provides three simple gradient styles. Gradients can be created from any number of colors you desire as long as at least two colors are provided. Don't forget that the contrasting text feature is also compatible with gradient colors!

**UIGradientStyles:**
* `UIGradientStyleLeftToRight` (UIGradientStyle.LeftToRight in Swift)
* `UIGradientStyleTopToBottom` (UIGradientStyle.TopToBottom in Swift)
* `UIGradientStyleRadial` (UIGradientStyle.Radial in Swift)

##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithGradientStyle:(UIGradientStyle)gradientStyle withFrame:(CGRect)frame andColors:(NSArray<UIColor *> *)colors];
```

###### Swift
``` swift
UIColor(gradientStyle:UIGradientStyle, withFrame:CGRect, andColors:[UIColor])
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
GradientColor(gradientStyle, frame, colors);
```

###### Swift
``` swift
GradientColor(gradientStyle, frame, colors)
```

**Objective-C Note**: If you use the Chameleon Shorthand, and use the `NSArray` literal ```@[]``` to set the array of colors, make sure you add parenthesis around it, or else you'll get an error.

Note: `UIGradientStyleRadial` only uses a maximum of 2 colors at the moment. So if more colors are provided, they will not show.

#### Hex Colors

One of the most requested features, *hex colors*, is now available. You can simply provide a hex string with or without a *#* sign:

##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithHexString:(NSString *)string];
```

###### Swift
``` swift
UIColor(hexString:string)
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
HexColor(hexString)
```

###### Swift
``` swift
HexColor(hexString)
```
#### Hex Values ![New](http://i.imgur.com/BX3b9ES.png)

Retrieving the `hexValue` of a UIColor is just as easy.

###### Objective-C
``` objective-c
[FlatGreen hexValue]; //Returns @"2ecc71"
```

###### Swift
``` swift
FlatGreen.hexValue //Returns @"2ecc71"
```

#### Lighter and Darker Colors

Sometimes all you need is a color a shade lighter or a shade darker. Well for those rare, but crucial moments, Chameleon's got you covered. You can now lighten any color the following way:

##### Normal Convention:
###### Objective-C
``` objective-c
[color lightenByPercentage:(CGFloat)percentage];
```

###### Swift
``` swift
color.lightenByPercentage(percentage: CGFloat)
```

You can also generate a darker version of a color:

##### Normal Convention:
###### Objective-C
``` objective-c
[color darkenByPercentage:(CGFloat)percentage];
```

###### Swift
``` swift
color.darkenByPercentage(percentage: CGFloat)
```

### Colors From Images

Chameleon now supports the extraction of colors from images. You can either generate both flat and non-flat color schemes from an image, or easily extract the average color.

To generate a color scheme simply do the following:
##### Normal Convention:
###### Objective-C
``` objective-c
[NSArray arrayOfColorsFromImage:(UIImage *)image withFlatScheme:(BOOL)flatScheme];
```

###### Swift (**Array extension missing**)
``` swift
NSArray(ofColorsFromImage: UIImage, withFlatScheme: Bool)
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
ColorsFromImage(image, isFlatScheme)
```

###### Swift
``` swift
ColorsFromImage(image, isFlatScheme)
```

To extract the average color from an image, you can also do:
##### Normal Convention:
###### Objective-C
``` objective-c
[UIColor colorWithAverageColorFromImage:(UIImage *)image];
```

###### Swift
``` swift
UIColor(averageColorFromImage: UIImage)
```

##### Chameleon Shorthand:
###### Objective-C
``` objective-c
AverageColorFromImage(image)
```

###### Swift
``` swift
AverageColorFromImage(image)
```

### UIStatusBarStyle Methods
#### Contrasting UIStatusBarStyle
Many apps on the market, even the most popular ones, overlook this aspect of a beautiful app: the status bar style. Chameleon has done something no other framework has... it has created a new status bar style: `UIStatusBarStyleContrast`. Whether you have a `ViewController` embedded in a `NavigationController`, or not, you can do the following:

##### Normal Convention:
###### Objective-C
``` objective-c
[self setStatusBarStyle:UIStatusBarStyleContrast];
```

###### Swift
``` swift
self.setStatusBarStyle(UIStatusBarStyleContrast)
```
###### **Note**: Make sure that the key *View controller-based status bar appearance* in **Info.plist** is set to `YES`.