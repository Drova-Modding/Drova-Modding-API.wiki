```csharp
using MelonLoader;
using Drova_Modding_API.Access;
using Il2CppCustomFramework.Localization;

//Main Class for MelonLoader, Your Mod Name, Version in format 0.0.0, Author Name
[assembly: MelonInfo(typeof(DrovaAPIWikiExample.DrovaAPIWikiExample_Main), "Drova API Wiki Example", "1.0.0", "Your Author Name", null)]
// For what game is the Mod? Let unchanged.
[assembly: MelonGame("Just2D", "Drova")]
// Set Drova_Modding_API as dependencies
[assembly: MelonAdditionalDependencies("Drova_Modding_API")]

namespace DrovaAPIWikiExample
{
    public class DrovaAPIWikiExample_Main : MelonMod
    {
        
    }
}
```