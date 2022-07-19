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
- better than doing this in UE5

## Make sure the normals are fine
- Use the command Unify mesh normals

## Export as FBX
- use these settings
- ![image](https://user-images.githubusercontent.com/44833796/179747294-ab8dd02e-454a-4596-8bcd-6c82ce5f24cd.png)
