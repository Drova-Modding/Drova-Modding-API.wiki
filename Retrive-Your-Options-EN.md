# Retrieving Options

To retrieve your Options you have `ConfigAccessor` for Config and `ActionKeyRegister` for Keybindings.

## Dropdown

```cs
if(ConfigAccessor.TryGetConfigValue<YourEnum>("YourOptionKey", out YourEnum value)) {
    // Value found
}
```

## Switches

```cs
if(ConfigAccessor.TryGetConfigValue<bool>("YourOptionKey", out bool value)) {
    // Value found
}
```

## Slider

### Int

```cs
if(ConfigAccessor.TryGetConfigValue<int>("YourOptionKey", out int value)) {
    // Value found
}
```

### Float

```cs
if(ConfigAccessor.TryGetConfigValue<float>("YourOptionKey", out float value)) {
    // Value found
}
```

## KeyBindings

```cs
KeyCode code = ActionKeyRegister.Instance.GetKeyCode("YourActionName"); 
// Or
KeyCode code = ActionKeyRegister.Instance["YourActionName"]
if(code != KeyCode.None) {
  // your action was found!
}
```