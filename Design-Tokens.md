# Overview
This document covers the basics of our design token system and how it is implemented internally. For details of how to customize tokens in your component or app, see [Overriding Tokens](https://github.com/microsoft/fluentui-android/wiki/Overriding-Tokens).

## Tokens
Design tokens come in three tiers.
* Global tokens are effectively friendly names for constants. These have no semantic meaning on their own. 
    * Example: `grey 64 = #A3A3A3`, `medium icon size = 24 pt`
* Alias tokens are imbued with semantic meaning. They should be derived from global tokens. Color-based alias tokens will have a number variants for different contexts (e.g. light mode, dark mode, high contrast, etc) and may vary from endpoint to endpoint.
    * Example: `neutral background 2 = gray 98 @ light, gray 36 @ dark`
* Control tokens define how a given control draws itself using alias tokens. This is most likely to be defined in a platform-specific manner.
    * Example: `button background = neutral background 2`
Our Android representation of tokens will reflect its hierarchy, with a unidirectional dependency hierarchy. Controls should only depend on Control tokens, without ever directly referring to an alias or global token.

# APIs
## Global Tokens
Let’s start with the basic definition of our global tokens. Below is a sample subset of various types of global tokens.

``` kotlin
@Parcelize
open class GlobalTokens : Parcelable {

    enum class BrandColorTokens {
        Color10,
        Color20,
        Color30,
        Color40,
        Color50,
        Color60,
        Color70,
        Color80,
        Color90,
        Color100,
        Color110,
        Color120,
        Color130,
        Color140,
        Color150,
        Color160
    }

    open val brandColor: TokenSet<BrandColorTokens, Color> by lazy {
        TokenSet { token ->
            when (token) {
                BrandColorTokens.Color10 -> Color(0xFF061724)
                BrandColorTokens.Color20 -> Color(0xFF082338)
                BrandColorTokens.Color30 -> Color(0xFF0A2E4A)
                BrandColorTokens.Color40 -> Color(0xFF0C3B5E)
                BrandColorTokens.Color50 -> Color(0xFF0E4775)
                BrandColorTokens.Color60 -> Color(0xFF0F548C)
                BrandColorTokens.Color70 -> Color(0xFF115EA3)
                BrandColorTokens.Color80 -> Color(0xFF0F6CBD)
                BrandColorTokens.Color90 -> Color(0xFF2886DE)
                BrandColorTokens.Color100 -> Color(0xFF479EF5)
                BrandColorTokens.Color110 -> Color(0xFF62ABF5)
                BrandColorTokens.Color120 -> Color(0xFF77B7F7)
                BrandColorTokens.Color130 -> Color(0xFF96C6FA)
                BrandColorTokens.Color140 -> Color(0xFFB4D6FA)
                BrandColorTokens.Color150 -> Color(0xFFCFE4FA)
                BrandColorTokens.Color160 -> Color(0xFFEBF3FC)
            }
        }
    }

    enum class ShadowTokens {
        Shadow02,
        Shadow04,
        Shadow08,
        Shadow16,
        Shadow28,
        Shadow64,
    }

    open val elevation: TokenSet<ShadowTokens, Dp> by lazy {
        TokenSet { token ->
            when (token) {
                ShadowTokens.Shadow02 -> 2.dp
                ShadowTokens.Shadow04 -> 4.dp
                ShadowTokens.Shadow08 -> 8.dp
                ShadowTokens.Shadow16 -> 16.dp
                ShadowTokens.Shadow28 -> 28.dp
                ShadowTokens.Shadow64 -> 64.dp
            }
        }
    }
}
```

These tokens can be read or modified by creating an instance of GlobalTokens and using publicly-accessible subscript notation for any given `TokenSet`.

## Alias Token

Alias tokens are similar to global tokens, with one large change: they should reference global tokens whenever possible. Their goal is to provide semantic meaning for the raw values defined in the global system.

``` kotlin
open class AliasTokens {

    protected var globalTokens: GlobalTokens = GlobalTokens()

    @Composable
    open fun updateGlobalToken() {
        this.globalTokens = FluentTheme.globalTokens
    }

    enum class NeutralBackgroundColorTokens {
        Background1,
        Background1Pressed,
        Background1Selected,
        Background2
    }

    open val neutralBackgroundColor: TokenSet<NeutralBackgroundColorTokens, FluentColor> by lazy {
        TokenSet { token ->
            when (token) {
                NeutralBackgroundColorTokens.Background1 ->
                    FluentColor(
                            light = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.White],
                            dark = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.Black],
                            colorful = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.White]
                    )

                NeutralBackgroundColorTokens.Background1Pressed ->
                    FluentColor(
                            light = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.Grey88],
                            dark = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.Grey18],
                            colorful = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.Grey88]
                    )

                NeutralBackgroundColorTokens.Background1Selected ->
                    FluentColor(
                            light = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.White],
                            dark = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.Grey14],
                            colorful = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.White]
                    )

                NeutralBackgroundColorTokens.Background2 ->
                    FluentColor(
                            light = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.White],
                            dark = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.Grey12],
                            colorful = this.globalTokens.neutralColor[GlobalTokens.NeutralColorTokens.White]
                    )
            }
        }
    }
```
Reading and writing values works much the same way for Alias tokens as for Globals.


## Control Token
Control token sets are simply the collection of tokens used by a single control. These should utilize Alias tokens whenever possible, though it may be necessary to reference a global token in cases where no such alias exists.

A default implementation of the component’s theme will exist alongside the component, providing clients the opportunity to inherit and override custom values for these tokens. Custom Control tokens can be provided for any control either upon instantiation or after presentation via a public property.

``` kotlin
@Parcelize
open class ButtonTokens : ControlToken, Parcelable {

    companion object {
        const val Type: String = "Button"
    }

    @Composable
    open fun iconColor(buttonInfo: ButtonInfo): StateColor {
        return when (buttonInfo.style) {
            ButtonStyle.Button ->
                StateColor(
                        rest = aliasTokens.neutralForegroundColor[AliasTokens.NeutralForegroundColorTokens.ForegroundOnColor].value(
                                themeMode = themeMode
                        ),
                        pressed = aliasTokens.neutralForegroundColor[AliasTokens.NeutralForegroundColorTokens.ForegroundOnColor].value(
                                themeMode = themeMode
                        ),
                        selected = aliasTokens.neutralForegroundColor[AliasTokens.NeutralForegroundColorTokens.ForegroundOnColor].value(
                                themeMode = themeMode
                        ),
                        focused = aliasTokens.neutralForegroundColor[AliasTokens.NeutralForegroundColorTokens.ForegroundOnColor].value(
                                themeMode = themeMode
                        ),
                        disabled = aliasTokens.neutralForegroundColor[AliasTokens.NeutralForegroundColorTokens.ForegroundDisable1].value(
                                themeMode = themeMode
                        )
                )

            ButtonStyle.OutlinedButton, ButtonStyle.TextButton ->
                StateColor(
                        rest = aliasTokens.brandForegroundColor[AliasTokens.BrandForegroundColorTokens.BrandForeground1].value(
                                themeMode = themeMode
                        ),
                        pressed = aliasTokens.brandForegroundColor[AliasTokens.BrandForegroundColorTokens.BrandForeground1Pressed].value(
                                themeMode = themeMode
                        ),
                        selected = aliasTokens.brandForegroundColor[AliasTokens.BrandForegroundColorTokens.BrandForeground1Selected].value(
                                themeMode = themeMode
                        ),
                        focused = aliasTokens.brandForegroundColor[AliasTokens.BrandForegroundColorTokens.BrandForeground1].value(
                                themeMode = themeMode
                        ),
                        disabled = aliasTokens.neutralForegroundColor[AliasTokens.NeutralForegroundColorTokens.ForegroundDisable1].value(
                                themeMode = themeMode
                        )
                )
        }
    }
}
```

## FluentTheme
As an app, the first step towards providing a custom Fluent UI appearance for your app is to extend and override the specific Control theme object(s) that you wish to override. Want to change button corner radii? Extend ButtonTokens and provide an alternate value. Once your custom tokens are available, they can be directly set on a control instance via a public property.

However, there is another way to set properties “globally”: `FluentTheme`.

`FluentTheme` represent a way to group together a custom set of tokens—global, alias, and control—and apply them holistically to a specific view hierarchy, window, or even the entire app.

For example, let’s say an app wants to remove all corner radii from Fluent. They can do so by overriding all BorderRadius properties on `GlobalTokens` like so:

``` kotlin
val aliasTokens = AliasTokens()
aliasTokens.neutralBackgroundColor[AliasTokens.NeutralBackgroundColorTokens.Background1] = FluentColor(
        light = Color.Red,
        dark = Color.Magenta
)
```

Next, this custom instance of GlobalTokens can be used to initialize a FluentTheme:
``` kotlin
FluentTheme(aliasTokens = AliasTokens()) {
    // Your code here
}
```

The FluentTheme wraps around the content to be created and provides updated values to the controls. If no relevant tokens can be found, then we will fall back to the FluentUI default values.

For more details, see [Overriding Tokens](https://github.com/microsoft/fluentui-android/wiki/Overriding-Tokens).

Note: Please go through [Android's interoperability documentation](https://developer.android.com/jetpack/compose/interop/interop-apis) to understand how to use XML based layouts and UI with Jetpack Compose and vice versa.
