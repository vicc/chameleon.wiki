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
