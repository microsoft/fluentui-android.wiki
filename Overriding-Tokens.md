This document explains how to override tokens from the Fluent Design System using FluentUI's Theming system.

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