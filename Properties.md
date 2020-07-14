The following properties can be passed to the `SelectInput`.

| **Prop**                  | **Type**           | **Default**               | **Description**                                 |
|---------------------------|--------------------|---------------------------|-------------------------------------------------|
| `enabled`                | `PropTypes.bool`   | true                     | Wether the picker is enabled or not |
| `mode`                    | `PropTypes.string` | 'dialog'                  | Picker mode on Android, 'dialog' or 'dropdown'  |
| `value`                   | `PropTypes.any`    | undefined                 | initial selected value                          
| `options`                 | `PropTypes.array`  | `[{ value: 0, label: '0'}]` | picker options
| `cancelKeyText`           | `PropTypes.string` | 'Cancel'                  | text of cancel button in buttons bar            |
| `submitKeyText`           | `PropTypes.string` | 'Done'                    | text of submit button in buttons bar
| `style`                   | [View#style](https://facebook.github.io/react-native/docs/view.html#style "View#style") | undefined | The style of the input's view |
| `labelStyle`              | [Text#style (iOS)](https://facebook.github.io/react-native/docs/text.html#style "Text#style") [Picker#style (Android)](https://reactnative.dev/docs/picker-style-props) | undefined | Style of the input's label |
| `buttonsTextStyle`  | [Text#style](https://facebook.github.io/react-native/docs/text.html#style "Text#style") | undefined                 | The style of the keyboard buttons (cancel/submit)                 |
| `buttonsViewStyle`      | [View#style](https://facebook.github.io/react-native/docs/view.html#style "View#style") | undefined                 |  The style of the keyboard button bar
| `pickerItemsStyle`  | [Text#style](https://facebook.github.io/react-native/docs/text.html#style "Text#style") | undefined                 | The style of the picker items                 |
| `pickerViewStyle`      | [View#style](https://facebook.github.io/react-native/docs/view.html#style "View#style") | undefined                 |  The style of the picker keyboard
| `onBeginEditing`          | `PropTypes.func`   | undefined                 | function that is called when keyboard is opened |
| `onEndEditing`            | `PropTypes.func`   | undefined                 | function that is called when input is canceled  |
| `onValueChange`            | `PropTypes.func`   | undefined                 | function that is called when value is changed   |
| `onSubmitEditing`         | `PropTypes.func`   | undefined                 | function that is called when input is submitted |