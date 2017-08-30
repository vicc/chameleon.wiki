# Colors From Images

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
