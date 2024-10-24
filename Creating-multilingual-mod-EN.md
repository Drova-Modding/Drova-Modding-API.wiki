# Subject to Change
Later it will be possible to register it ahead of time and with jsons or your own custom .loc files.

# Register your translations
To register your translations you need to override `OnSceneWasLoaded` in your Core class of the `MelonMod`.
When the main menu was loaded, we can register our languages into their system and are able to request our translation.

```cs
public const string MainScene = "Scene_MainMenu";

public override void OnSceneWasLoaded(int buildIndex, string sceneName)
{
    if (sceneName == MainScene) {
        LocalizationAccess.CreateLocalizationEntries(
        [
             new("Hello", "Hallo", Il2CppCustomFramework.Localization.LocalizationDB.ELanguage.de),
             new("Hello", "Hello", Il2CppCustomFramework.Localization.LocalizationDB.ELanguage.en),
             new("Hello", "Bonjour", Il2CppCustomFramework.Localization.LocalizationDB.ELanguage.fr),
        ], "ExmapleMod");
    }
}
```
And you can access at runtime with 
```cs
string yourTranslationInTheCurrentLanguage = LocalizationAccess.GetLocalizedString("ExampleMod", "Hello").GetLocalizedString(null);
```
