# Raycasting Layers
The Raycasting Layers can be found under 
```cs
using Il2CppDrova;
```
The class is `RaycastUtil` which provides static access to probably all the layers, inlcuding light, obstacles, player and hit layers.
There are also convenient methods for obstacles and light masks see here:
```cs
RaycastUtil.GetBigObstacleMask();
RaycastUtil.GetAllObstacleMask();
RaycastUtil.GetDynamicMask();
RaycastUtil.GetSmallObstacleMask();
RaycastUtil.IsAnyLightLayer(int layer);
```  