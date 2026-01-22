# View Lods
- Similar to Resolution Lods, View lods are what you see, however different. Resolution lods are what you see from the outside. Standing looking at a vehicle is the resolution lod. The view lods dictate what you see from the "Inside". There are three types of View lods. All three will be explained below. 

## View Pilot
- ``View pilot`` is either the driver or "holder" of the model. If you are holding a weapon in your hands, what you see is the ``View Pilot`` LOD,. Anytime you are seeing a model your interacting with in first person, that is a ``View Pilot LOD``. A ``View Pilot lod`` *in most cases* can simply be the res lod copied and pasted. They require similar information, for example with weapons, a ``View LOD`` will require the same proxies a ``Resolution LOD`` will.

- However in some cases, when you may want to be more detailed, a View Pilot may hold more information than a Res lod. This could be the magazine indicator on a weapon, or some other detail only needed in first person. This information is held in the ``View pilot`` to help server performance, so not everyone is rendering that information. Just you.

## View Cargo
- This is the First Person view in a vehicle. Similar to ``View Pilot`` This will be similar to the resolution lod, however it will hold extra information only the people in the vehicle need to render, like a speedometer, or vehicle information. ``View Cargo`` is specifically for vehicles, however remember that vehicles are more than cars. Static objects are also "vehicles" and can have a ``View cargo`` if need be. 

## View Gunner
- This is the First Person View in gunner seat of a vehicle. Remember that in arma, a ``turret`` is a different seat then a driver. A person driving the car cannot also be in a turret seat, they are sperate. This would be the difference between a ``View Cargo`` and ``View Gunner``. A ``View Gunner`` lod would be for your Turret seats. This would be what your turret seats see. So the terminal for a weapon, or how your player interacts with a turret. Any time there is a Turret Seat, there is a ``View Gunner`` LOD information. 

- These lods should separate information and model information to save server and player performance. There's no reason that a player outside of a vehicle needs to render the gunners view of a vehicle, so ensure to create different Views to incorporate this. 

- In blender, it's simply different types of lods under the Object Builder: LOD Properties.
<img width="394" height="301" alt="image" src="https://github.com/user-attachments/assets/29cb1360-e48f-41c5-8933-e26d1c53932c" />
