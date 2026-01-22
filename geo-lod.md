# Geometry Lods
- ``Geo Lods`` are how models affect other models. When you shoot something, your hitting a geo lod. When you walk on something. your walking on a Geo Lod. These lods hold the physical interactons of the world. There are different types of geo lods and depending on the complexity of the model depends on the needs of each LOD.

- Now to start, I need to explain two things, 1) I failed geometry in college so this will be so chatgpt'd in many areas. 2) Geo Lods need to be completely convex. They should be simple shapes with no open faces. Ideally geo lods are a bunch of squares and rectangles put together. There are no curves or open faces or fancy parts in a geo lod. A geo lod is simple, remember that. 

## Base GEO Lods
- Geo lods build on each other. Technically there are 5 types of Geo lods, however if you don't have 1 or 2, arma will assume the information from your base GEO lod applies to the rest. You can do simple GEO lods for things like a cube, or maybe a weapon, but as things get more difficult, thus the needs for more geo lods. GEO lods should always include the property``autocenter=0``. This will position the geo lods properly. 

- Geo lods will also include the "weight information" of the model. Now this doesn't mean weight painting but weight en mass. When you drop the model on the ground in needs some level of weight and this is where it get's it from. Clocks tools makes this super simple *I'd kiss clock for his blender tools and you should too**. 

- Under the object builder tab on the right side of the view screen, there is a section called ``Vertex Mass Editing`` Here you can apply weight. The weight should be Distributed not set on each, so that the weight is evenly distrusted, other wise it puts the same weight on each vertex. Past that, all a GEO Lod needs is the Triangulate modified and a vertex group per object(To make your life easy, once your done just hit the three cubes in the vertex group section and it'll do it for you) and your good!
<img width="224" height="491" alt="image" src="https://github.com/user-attachments/assets/4127ebbe-b6a2-4a78-812a-2920dfa4ef64" />


## Fire Geometry Lod
- This lod defines how a model interacts specifically with bullets and other projectiles. Take this as your hit box in elden ring, were this lod is, it can be hit. 

- Now in simple cases you have no need for a seperate fire geo than a regular geo. This goes to the complexity of your model. For example, Lets say you have the barricade below. A regular geo lod may just be around 4-5 boxes to cover the whole barricade and move on. A fire geo specifically would be around 7 boxes, to allow bullets to pass through the holes but not the rest of the model. This is the big difference between a Fire GEO and a regular GEO. 

- Remember that you don't *need* a Fire Geo. If you don't add it, Arma 3 will manually assume that your normal GEO lod will hold this information. A Fire-Geo simply just adds more detailt to what can and cannot be shot
<img width="621" height="521" alt="image" src="https://github.com/user-attachments/assets/994eaee3-1f53-464d-89a8-1f832c123faa" />
