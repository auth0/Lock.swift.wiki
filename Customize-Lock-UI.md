Lock UI can be customised by creating your own `A0Theme` and overriding the default one before displaying `A0LockViewController`:

```objc
A0Theme *myAwesomeTheme = [[A0Theme alloc] init];
//Customize your theme
[[A0Theme sharedInstance] registerTheme:myAwesomeTheme];
```
```swift
let myAwesomeTheme = A0Theme()
//Customize your theme
A0Theme.sharedInstance().registerTheme(myAwesomeTheme)
```

## How to configure `A0Theme`

**Lock**'s UI is composed of several parts that can be customised
Here is a list of the available values that can be customised:

###Primary Button
* A0ThemePrimaryButtonNormalColor
* A0ThemePrimaryButtonHighlightedColor
* A0ThemePrimaryButtonFont
* A0ThemePrimaryButtonTextColor

###Secondary Button
* A0ThemeSecondaryButtonBackgroundColor
* A0ThemeSecondaryButtonTextColor
* A0ThemeSecondaryButtonTextColor

###TextField
* A0ThemeTextFieldFont
* A0ThemeTextFieldTextColor
* A0ThemeTextFieldPlaceholderTextColor
* A0ThemeTextFieldIconColor

###Title
* A0ThemeTitleFont
* A0ThemeTitleTextColor
* A0ThemeIconBackgroundColor
* A0ThemeIconImageName
* A0ThemeScreenBackgroundColor
* A0ThemeScreenBackgroundImageName

###Other
* A0ThemeSeparatorTextColor
* A0ThemeDescriptionFont
* A0ThemeDescriptionTextColor
