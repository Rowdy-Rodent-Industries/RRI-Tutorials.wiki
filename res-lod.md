#Resolution Lods
- Resolution lods are the physical lods you see. These lods will hold arguably the most information, as they include the proxies and textures that affect how things sit on the model and look. Typically there are multiple Resolution Lods per model, and with each res lod the model will get more and more simplistic(Typically this is just done with a decimate modifier). This is to allow the engine to scale down the model to either the players graphics settings or scale for distance so that you aren't having to render 4k models the entire time. 

- Resolution lods include information like Selections and vetex groups. These vertex groups will define things like texture selections, as well as bones of the model. For example in the image below I have Camo1, Camo2, and Trigger. Camo1 and Camo2 define texture selections, and hold different parts of the model. Trigger is the entire trigger selection, which will be defined as a bone in the model.cfg.
<img width="408" height="282" alt="image" src="https://github.com/user-attachments/assets/baf41884-1051-4578-93a8-7b5144f5560a" />

##Data Section
- In blender, under the Object Builder: LOD Properties, this lod is simply defined as a resolution lod. The resolution index should be which version of the res lod your working with, 1 being the highest quality and the further along you get the lower quality it should get. Under named properties, apply ``lodnoshadow = 1`` as in most cases, res lods aren't convext enough to apply shadows correctly. This explained in the [Geometry Lod](geo-lod) post.
<img width="406" height="316" alt="image" src="https://github.com/user-attachments/assets/6b1d7b57-62f9-4bdf-88ad-977ade3eca54" />

##Material Section
- Within the materials, you don't need to apply much information here. You should create different material selections based off of your camo selections. So if you have two camos, you should have two materials. This does not mean different UV's, just different selections of that UV. So for example, the barrel of the gun may be a separate selection than the rest of the gun so its emissive. It can all be under the same UV but different MATERIAL selection. 

- For the Object Builder: Material Properties, you should apply your _CO texture and your RVMAT for each material. Make sure to remove any leading \ in your file paths as each file path should start with a folder. Additionally if your file path starts with a drive name, like P: or C: remove that too as it will cause issues with your import.
<img width="405" height="705" alt="image" src="https://github.com/user-attachments/assets/991f8a06-e191-44d3-930e-662420bd62d8" />

##Modifiers Section
- Under modifiers, its pretty simple. Each LOD of the model should get a triangulate modifier *arma is old and hates faces with more than three points, so we make sure that every face is a tri*. With resolution lods you should also put a decimate modified, and with each res lod, lower the ratio so that your model matches the resolution index. For me, typically, as Index 1 the Decimate ratio is at 1. For Index 2, the decimate ratio is around 0.7-0.5, and then for Index 3, the decimate ratio is around 0.5-0.3 depending on the model. This is rather loose and subjective to each model. If a model is inherently simple *like a box or square* then it may not need 2 or 3 res lods, compared to a vehicle which might need 4 res lods. It all depends on the model and the quality of said model
<img width="408" height="395" alt="image" src="https://github.com/user-attachments/assets/c7dba4e3-e2bc-43c5-91aa-77cb60987941" />


## Proxies
- Arma 3 Proxies are included in the resolution LOD as well as a few other lods. Proxies are where things are position on the model in relation the model itself. So for example on a weapon, the position of the Scope and bipod are proxied. Proxies can be assigned in blender and need to be done correctly so your attachments line up properly. Below is the full list of things that I know can be proxied 

- Sights
- Pointers (flashlights, lasers, etc)
- Supressors
- Underbarrel attachments (Bipods, Foregrips, ETC)
- Magazines
- MuzzleEffects

- Each of these will need a proxy to be applied properly on a weapon. Even if you don't intend to add them yourself, mods should always be made with others in mind. Others may wish to add a scope or suppressor to your weapon and giving them the ability to so make you a better modder over all

**Pointer proxies are odd, they need to be rotated on the x-axis by 270 degrees and then adjusted that way. don't ask its better if you don't**

- Proxies are technically right triangles. The vertex at the opposite of the hypotenuse is where the attachment will physically go. The direct the triangle itself is facing will dictate the direction the attachment will face. The only time you want the face to be facing the player, or you, is with a muzzle flash. Every other proxy should be facing outward. Below is a picture of a fully proxied weapon and what they're named. 

1. Magazine Proxy
2. Scope Proxy
3. Under barrel Proxy
4. Suppressor Proxy
5. MuzzleFlash proxy
6. Pointer Proxy (Remember its rotated along the X-axis. Think about how the laser sight on the side of the gun is put on sideways, this is how the side ways works)
<img width="1442" height="1101" alt="image" src="https://github.com/user-attachments/assets/7ad116e5-456d-4758-b7a8-5cdc309049ab" />

### How do I add proxies?
- In blender, you can add a proxy like any other object with the same keybind.
- With your resolution lod selected, hit `shift + a` and the following menu will appear. At the very bottom you will see an option for `arma-3 proxy`
<img width="393" height="481" alt="image" src="https://github.com/user-attachments/assets/1eff3d71-dd79-4545-be4a-40269790afdc" />

- Once you had added a proxy and selected it, on the right side in the `materials` tab, you will see a new option called `Proxy Properties`.
- In the clipboard on the left side, it will provide all the default proxies listed above except for muzzleflash.
- For a muzzleflash, you will need to input the path to the muzzleflash P3D in the proxy to get it to properly function
<img width="715" height="213" alt="image" src="https://github.com/user-attachments/assets/26d1c839-cbdd-41cc-9201-7ff2e1dcfe06" />
