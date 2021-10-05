## Available props

| Name              | Type         | Default                  | Description                                           |
| ----------------- | ------------ | ------------------------ | ----------------------------------------------------- |
| listItems         | object array | []                       | List of checkboxes                                    |
| selectedListItems | object array | []                       | List of selected items(subset of `listItems`)         |
| headerName        | string       | ''                       | Shows header with the given name                      |
| listItemStyle     | object       | {}                       | Each check list style                                 |
| checkboxProp      | object       | {}                       | Custom checkbox style                                 |
| textProp          | object       | [See here](#textprop)    | Props for checkbox Text component                     |
| headerStyle       | object       | [See here](#headerstyle) | Header check list style                               |
| onChange          | function     | null                     | Fires on each checkbox select or deselect             |
| onLoading         | function     | null                     | When the list is empty and a loader needs to be shown |
| theme             | string       | #1A237E                  | Custom theme color for checkbox                       |

### textProp

Supports all the Text component [props](https://reactnative.dev/docs/text#props). Pass them as [object](https://stackoverflow.com/a/49081573/1682995).

Default:

```js
{
  numberOfLines: 1,
  style:
  {
    fontSize: 14,
    color: '#626262',
  },
}
```

### headerStyle

Header wrapper is a TouchableWithoutFeedback component, so it supports all the corresponding [View styles](https://reactnative.dev/docs/view-style-props).

To add styles for the Text component in the header, give another subobject with key `text` containing [styles](https://reactnative.dev/docs/text-style-props) for the text.

Default:

```js
{
  padding: 10,
  flexDirection: 'row',
  alignItems: 'center',
  backgroundColor: 'black',
  text: {
    color: 'white',
    fontWeight: 'bold',
    fontSize: 16,
  },
}
```
