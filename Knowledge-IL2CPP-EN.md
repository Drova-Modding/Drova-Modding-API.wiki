# Failure During invoking native->managed trampoline
It means that something did not go well! You may ask what now, but often there is no solution to it. Sometimes you get a pointer in <xAddress> which you can lookup, but if nothing comes, than its most likely a null pointer you are using somewhere. Best to check Methods like `GetComponent<>`or `UnityEngine.Object.Find`. 

# Don't`s
- Generics are not allowed on custom MonoBehaviours
- Start/Awake UnityEngine MonoBehaviour Callback can't get invoked and returns the failure `During invoking native->managed trampoline`
- You can't override virtual Methods
- You can't inherit abstract classes