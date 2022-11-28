So thats my first attempt to describe what actually InteractionLayer.gd doing!

It it's actually just signal listener class, that listening to Interactable objects signals that being emitted when target presses E while has some InteractableObject instance colliding with player's Interaction Ray.

on_Interaction(body, target):

Getting a target's object type first, there is currently 4 for of them:

0 - Door - expecting to execute player teleport or just open the door, they could be locked tho 


1 - NPC - expecting to start dialogue line, if not hostile. If interacting with dead NPCs may open his inventory when we'll make that inventory XD 


2 - Container - expects to open an container with items 


3 - HasEffect - casts effect on player that ones that being added in singleton Effects.gd. EffectObject have "magnitude" parameter that works as multiplier for base effect numbers. 


How to add new object???

Well I though I made that easy as possible, so we importing the mesh itself first.

1) Let's just drag and drop .glb file in the assets folder. glb format is what our modelers if working with, it plays very nice with Godot as people say.



![wiki1](https://user-images.githubusercontent.com/45656368/204162493-0b29badc-cfc2-46f5-a155-73f9ad1a2184.png)



2) Double click on .glb file will offer you to create new scene, we chose "New inherited". 
IMPORTANT: Set your import Root Node to StaticBody when doing that.

![wiki 3 4](https://user-images.githubusercontent.com/45656368/204163347-148f5780-d07e-42bb-b275-6294220b2d2c.png)



Aight now we have a scene with our object, open a scene, choose MeshInstance (gray one), in the editor click "Mesh" and chose "Create Trimesh Static body"

![wiki 3](https://user-images.githubusercontent.com/45656368/204162987-45317170-0eab-4ea4-803a-f5e38977c529.png)

3) Aight now hook up "InteractableObject" script to it, you can chose from few of them, in our case let's make EffectObject. Attach script to STATIC BODY


Now let's place somewhere in World, I'll place it in the Basement of doom, cause for now there is no exit from this place, so let's do it.

![wiki 4](https://user-images.githubusercontent.com/45656368/204163182-3cf65438-90c9-40b5-88df-3d3c8949e3a0.png)

It is done. Let's now write quick effect for that.


I added new type for Effect object called TELEPORT. 

![Wiki 5](https://user-images.githubusercontent.com/45656368/204164425-cfa48361-b981-4b63-971b-e70fa292496f.png)



Now I can chose it in editor. I want this teleport to lead in our new village, so I'm adding new var for export that points out to village scene.


![wiki 6 1](https://user-images.githubusercontent.com/45656368/204164162-4f4970dc-8f8a-4c1a-aaba-f44ae5870304.png)


Now I'm going to add new effect method and link him to InteractionLayer.

![wiki 7](https://user-images.githubusercontent.com/45656368/204163796-c11b9aff-9082-40c7-b490-ae2e0b5fb3a8.png)

Looks good)

Now in interaction layer:

![wiki 8](https://user-images.githubusercontent.com/45656368/204164062-b7ff9144-82ec-4ae3-abc5-1285e288dd63.png)


I made another match check for 0 (teleport effect).

So thats how we built reusable teleporter... place in anywhere and it will do the same.
It will also work if you attach teleport effect to another object. 


Looks messy, but kinda working abstraction :D 