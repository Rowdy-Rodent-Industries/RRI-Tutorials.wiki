# Memory Lods
- ``Memory Lods`` are similar to proxies but different. They define information on a model as to where things "go" ish. Where a Proxy may define where a scope goes on a gun, a mem lod will define where the bullet spawns and shoots from on that same gun. Mem lods and Proxies work hand in hand. 

- The complexity of the Memory LOD is based off of the complexity of the model you are importing. In most cases things like vehicles and weapons need far more Memory LOD than a grenade or static object. Additionally, each part of the memory LOD should be defined in a ``Model.cfg``. Memory Points are only good when defined somewhere, otherwise they just are points on a model. 

## The annoying part
- Memory lods can be rather simple but also difficult. In many cases, and annoyingly so, arma has decide what certain mem points should be called. For example on a weapon, where a bullet "spawns" is called ``Usti Hlavne ``, and the direction said bullet goes is defined by a point called ``Konnec Hlavne``. While in other instances, technically the memory point for the muzzle flash is ``Zashlesh``, you can also call it ``Muzzleflash`` as you are redefining that in your ``model.cfg``

- Now you may ask yourself, "Rat, why not redefine Usti Hlavne and Konec Hlavne too so that you don't have to learn chech?" The answer? It don't work like that champ, now get started with duolingo. 

## Axis
- Memory LODs are where Axex are found. Axes are like the limits of an animation. For example there is a ``Trigger_Axis`` to define where the trigger should "Rotate" around. Similarly there is a ``Bolt_Axis`` to define where the bolt start and stops in its animation on a bolt action. Axes simply define the limits of an animation. You Need an axis for every rotation or translation, otherwise the door on your model is just gonna fuck off to nowhere when you apply your opening animation to it

## In blender
- In blender, you can just take a plane, merge it down to a point and place it where it needs to go. Each ``Memory Point`` should be its own vertex group as show in the picture below. As stated above as well, each ``Memory Point`` Needs to be define in a ``Model.cfg`` as well
<img width="403" height="284" alt="image" src="https://github.com/user-attachments/assets/6dddf09c-913e-4697-b09c-29254ddbb122" />
