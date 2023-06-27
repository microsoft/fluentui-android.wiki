# Button
**Package: com.microsoft.fluentui.tokenized.controls**\
\
API to create a button, containing icon as well as text.
### Params
| Parameter | Type | Description | Is Parameter Mandatory | Default Value for non-mandatory params |
| --- | --- | --- | --- | --- |
| onClick | function | OnClick behaviour for the button | Yes | N/A |
| modifier | Modifier | Optional modifier for Button | No | Modifier|
| style | enum | Style of Button. | No | ButtonStyle.Button |
| size | enum | Size of Button. | No | ButtonSize.Medium |
| enabled | boolean | Boolean for enabling/disabling button. | No | true |
| interactionSource | InteractionSource | Interaction Source to handle user interactions | No | remember{ InteractionSource() } |
| icon | ImageVector | ImageVector for Icon Content on button. | No | null |
| text | string | String to be displayed as text on button. | No | null |
| contentDescription | string | Content Description for Icon. | No | null |
| buttonTokens | any | Tokens to customize appearance of button. | No | null |

### Control Tokens
|Token|Description|Return Type|
|-----|-----------|-----------|
| iconColor | Sets the icon color | StateColor |
| textColor | Sets the text color | StateColor |
| backgroundBrush | Sets the background color | StateBrush |
| borderStroke | Sets the border width and color | StateBorderStroke |
| cornerRadius | Sets the corner's radius | Dp |
| iconSize | Sets the Icon's size | Dp |
| typography | Sets the formatting of the text | TextStyle |
| padding | Sets the padding for the content in Button | PaddingValues |
| spacing | Sets the spacing between icon and text | Dp |
| fixedHeight | Sets the height for the button | Dp |