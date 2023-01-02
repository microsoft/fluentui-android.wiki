StateColor: 

FluentColor : It is hold color for both light & dark mode. If the dark color is not set then the light color would be used for same. It emit the color as per the mode set in FluentTheme.

``` kotlin
data class FluentColor(
    val light: Color,
    val dark: Color = light,
)
```

FluentStyle: It represents the style of control. Its values are Netural or Brand.