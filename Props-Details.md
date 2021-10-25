## headerStyle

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
NOTE: `text` style is available from v1.1.0. 
