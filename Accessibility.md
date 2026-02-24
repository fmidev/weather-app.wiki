All components and views should support accessibility. UI should be scalable to 200% and all non-text components should have accessibility labels for screen readers. There are some components and helper functions to make development easier.

## Components

Use these instead of `Text` and `Icon`

```
import Text from '@components/common/AppText';
import Icon from '@components/common/ScalableIcon';
```

`AppText` is drop-in replacement for Text component from react-native, but it limits scaling to 200%, because it is usually hard to support bigger scale factors. `ScalableIcon` does same for icons.

There is also `AccessibleTouchableOpacity` component that is drop-in replacement for `TouchableOpacity from react-native. However, it only sets `minHeight` and `maxHeight` to 44 dp so it is often same to use TouchableOpacity.

## Functions

## Other notes

Accessibility Inspector in MacOS is often easiest way to test how app works with screen readers and it mostly works same way as VoiceOver in iOS. However, dates and times are read differently. Accessibility Inspector usually reads dates and times better than VoiceOver so those should be tested with VoiceOver in real device.