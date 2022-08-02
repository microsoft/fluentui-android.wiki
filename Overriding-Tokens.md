This document explains how to override tokens from the Fluent Design System using FluentUI's Theming system.

# Overriding Global Tokens
Global tokens are our most fundamental atoms of design information. Overriding these values will likely have significant impact across your app, and is not recommended.

However, there are occasionally scenarios where this will be helpful. To do so, create a unique instance of `GlobalTokens` and provide custom values for any token.

## Method 1 (Update Object)
Create an object of GlobalTokens, update it and pass it to FluentTheme
``` kotlin
val globalTokens = GlobalTokens()
globalTokens.brandColor[GlobalTokens.BrandColorTokens.Color10] = Color(0xFF082338)

FluentTheme(globalTokens = globalTokens) {
    // Your code here
}
```

## Method 2 (Override Class)
Extend GlobalTokens class and update complete properties which is then passed to FluentTheme.
``` kotlin
//GlobalTokens.kt
@Parcelize
open class GlobalTokens : Parcelable {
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
}
```
``` kotlin 
// MyGlobalTokens.kt
class MyGlobalTokens : GlobalTokens() {
    override val brandColor: TokenSet<BrandColorTokens, Color> by lazy {
        TokenSet { token ->
            when (token) {
                BrandColorTokens.Color10 -> Color(0xFF443168)
                BrandColorTokens.Color20 -> Color(0xFF584183)
                BrandColorTokens.Color30 -> Color(0xFF430E60)
                BrandColorTokens.Color40 -> Color(0xFF7B64A3)
                BrandColorTokens.Color50 -> Color(0xFF5B1382)
                BrandColorTokens.Color60 -> Color(0xFF6C179A)
                BrandColorTokens.Color70 -> Color(0xFF9D87C4)
                BrandColorTokens.Color80 -> Color(0xFF7719AA)
                BrandColorTokens.Color90 -> Color(0xFF862EB5)
                BrandColorTokens.Color100 -> Color(0xFFC0AAE4)
                BrandColorTokens.Color110 -> Color(0xFFCEBBED)
                BrandColorTokens.Color120 -> Color(0xFFDCCDF6)
                BrandColorTokens.Color130 -> Color(0xFFA864CD)
                BrandColorTokens.Color140 -> Color(0xFFEADEFF)
                BrandColorTokens.Color150 -> Color(0xFFD1ABE6)
                BrandColorTokens.Color160 -> Color(0xFFE6D1F2)
            }
        }
    }
}
```

``` kotlin
var globalTokens by rememberSaveable { mutableStateOf(GlobalTokens()) }

FluentTheme(globalTokens = globalTokens) {
    Column(verticalArrangement = Arrangement.spacedBy(5.dp, Alignment.CenterVertically)) {
        Row(
                horizontalArrangement = Arrangement.spacedBy(5.dp, Alignment.CenterHorizontally),
                modifier = Modifier.fillMaxWidth()
        ) {
            Button(onClick = { globalTokens = GlobalTokens() }, text = "Theme1")
            Button(onClick = { globalTokens = MyGlobalTokens() }, text = "Theme2")
        }
        CreateButtons()
    }
}
```

# Overriding Alias Tokens
Like global tokens, alias tokens are stored on the FluentTheme object, so overriding them uses the same mechanism as described in [Overriding Global Tokens](https://github.com/microsoft/fluentui-android/wiki/Overriding-Tokens#overriding-global-tokens).

# Overriding Control Tokens
Like global tokens, control tokens are stored on the FluentTheme object, so overriding them uses the same mechanism as described in [Overriding Global Tokens](https://github.com/microsoft/fluentui-android/wiki/Overriding-Tokens#overriding-global-tokens). These tokens are updated for every control inside the scope of mentioned FluentTheme call. 

Another way to update control token is to pass it in the control call itself. This has the benefit of updating only a specific instance of control and not all of them. Similar to methods seen in Overriding Global Tokens, the custom ControlToken object can be created either by sub classing or by updating properties. 

``` kotlin
@Composable
fun Button(
        ....
        buttonTokens: ButtonTokens? = null,
        ....
)
```

# App Theme Controller
App Theme Controller is a singleton object used to handle an app wide theme. Since a theme is combination of global, alias and all control tokens, the app theme controller works by handling these values across activities. FluentTheme's default values are picked from AppThemeController and therefore, using a FluentTheme without customization provides App Theme to the section. 

``` kotlin
@Composable
fun FluentTheme(
        globalTokens: GlobalTokens? = null,
        aliasTokens: AliasTokens? = null,
        controlTokens: ControlTokens? = null,
        themeMode: ThemeMode = ThemeMode.Auto,
        content: @Composable () -> Unit
) {
    val appGlobalToken by AppThemeController.observeGlobalToken(initial = GlobalTokens())
    val appAliasTokens by AppThemeController.observeAliasToken(initial = AliasTokens())
    val appControlTokens by AppThemeController.observeControlToken(initial = ControlTokens())

    CompositionLocalProvider(
            LocalGlobalTokens provides (globalTokens ?: appGlobalToken),
            LocalAliasTokens provides (aliasTokens ?: appAliasTokens),
            LocalControlTokens provides (controlTokens ?: appControlTokens),
            LocalThemeMode provides themeMode
    ) {
        LocalAliasTokens.current.updateGlobalToken()
        content()
    }
}
```

## APIs
``` kotlin
updateGlobalTokens(overrideGlobalTokens: GlobalTokens)
updateAliasTokens(overrideAliasTokens: AliasTokens)
updateControlTokens(overrideControlTokens: ControlTokens)
```

Note: Control Token customization provided directly to control has the highest priority and so updates via AppThemeController won't be visible there. Similary, if a FluentTheme call is customised, app wide change for that specific token type won't be visible in the section. 