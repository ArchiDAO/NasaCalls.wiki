## Make everything solid mesh
- Anything which is one-sided will be transparent in UE
- If we place a camera into an interior of a mesh, UE5 makes the back faces transparent - meaning we canot use it, it won't be visible.
- Model everything as a shell with some thickness
- Every object must be closed mesh
- preferably a quad mesh (using QuadRemesh command)

![image](https://user-images.githubusercontent.com/44833796/179750892-3c9881b9-2e0d-4e53-8c66-9da8301a3993.png)
![image](https://user-images.githubusercontent.com/44833796/179751075-b532c67c-d31c-4ebc-afb8-040a3533d6c5.png)


## Check the object's origin
- If it is a building, keep the origin in the middle of the first landing pod from Jirka's project
- If it is an object, move it so that the Rhino origin 0,0,0 is right below it (it helps with manipulation in UE5)
 
## Assign different materials to different objects
- better than doing this in UE5 (it is harder than expected...)

## Make sure the normals are fine
- Use the command Unify mesh normals

## Export as FBX
- each object has one material and is not joined with other meshes
- use these settings
- ![image](https://user-images.githubusercontent.com/44833796/179747294-ab8dd02e-454a-4596-8bcd-6c82ce5f24cd.png)

## Import it to Blender
- select everything which should be one object
- export FBX
![image](https://user-images.githubusercontent.com/44833796/180206566-f990c131-4559-4eb2-9771-ace83dd266f8.png)
![image](https://user-images.githubusercontent.com/44833796/180206652-46173e65-48ae-494b-a0ad-18afd699c0f7.png)

This way the materials are kept and not overwritten by the first one. That means, we have a nice one object in UE5 which has some parts assigned to different materials -> Looks so much better! :D
![image](https://user-images.githubusercontent.com/44833796/180206344-c32e87e9-10a7-4282-b267-8d911fd63ecf.png)




