# First steps

## Creation
The Option Menu is dynamically created and requires you to register to `OptionMenuAccess.Instance.OnOptionMenuOpen`.

_You should not unregister from the callback, because when you switch into the game, the option menu gets destroyed. But of course, you should unsubscribe from it when the Application closes._


In this callback you need to create your Panel with
```cs
Sprite yourSprite; // Icon from the Panel
Transform parent = OptionMenuAccess.Instance.AddPanel(yourSprite, "GUI_Button_OptionTab_X"); 
if(!panel) return; // Panel already created
```

Now you are able to create the options in the Panel with
```cs
// ...
if(!panel) return; // Panel already created
OptionMenuAccess.Instance.GetBuilder(parent)
```

This uses the common Builder Pattern

and to create it just call at the end `.Build()`.

### Dropdowns
```cs
enum Test {
    Yes,
    No
}

Dictionary<Test, LocalizedString> pairs = new()
{
      { Test.No, new LocalizedString("ExampleMod", "ExampleModDropdownItem") },
      { Test.Yes, new LocalizedString("ExampleMod", "ExampleModDropdownItem2") }
};

OptionMenuAccess.Instance.GetBuilder(parent)
                .CreateDropdown(LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModDropdown"), "ExampleModModDropdown", pairs, Test.No)
```
The first param of `CreateDropdown` is the title of it, 
the second is the option key,
the third are the dropdown values, with the enum as Key and their displayed text as Value,
the fourth is the default, when the user did not changed yet the option, otherwise its ignored.

### Title

![image](https://github.com/user-attachments/assets/c44a3b80-cc0c-4e2c-8853-b4320ca4395c)

```cs
OptionMenuAccess.Instance.GetBuilder(parent)
    .CreateTitle(LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModTitle"))
```


### Disclaimer 

![image](https://github.com/user-attachments/assets/1edae02d-65bf-4a8c-916a-0ea8e06b562a)

```cs
OptionMenuAccess.Instance.GetBuilder(parent)
    .CreateDisclaimer(LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModDisclaimer"))
```

### Header

![image](https://github.com/user-attachments/assets/1fdc9d77-6b28-45af-b939-60cb61868ebe)

```cs
OptionMenuAccess.Instance.GetBuilder(parent)
    .CreateHeader(LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModHeader"))
```

### Switches

![image](https://github.com/user-attachments/assets/e89b4252-52ac-40fe-9d0c-97495ac8cb00)

```cs
OptionMenuAccess.Instance.GetBuilder(parent)
   .CreateSwitch(LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModSwitch"), LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModSwitch_On"), LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModSwitch_Off"), "ExampleModAllow")
```

First argument is the title,
second is the displayed on value,
third is the displayed off value,
fourth is the optionKey

### Slider

![image](https://github.com/user-attachments/assets/457bc812-3fba-40fb-affb-0c9480fcfcf6)

Slider comes with 2 Variants, one for floats and one for ints.

```cs
OptionMenuAccess.Instance.GetBuilder(parent)
     .CreateSlider(LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModSliderInt"), "ExampleModSliderInt", 0)
     .CreateSlider(LocalizationAccess.GetLocalizedString("ExampleMod", "ExampleModSliderFloat"), "ExampleModSliderFloat", 0.0f)
```

The first argument is the title,
the second is the option key,
the third let you either create a float or int, depending on what value you give in, for the min value
fourth is max value with default to 100
fifth is defaultValue with default to 0, which is ignored when the user already set a value
sixth is float specific and allows you to only set whole numbers