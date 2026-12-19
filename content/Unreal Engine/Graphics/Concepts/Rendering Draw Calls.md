
# Resources
- [Mesh Drawing Pipeline](https://dev.epicgames.com/documentation/unreal-engine/mesh-drawing-pipeline-in-unreal-engine)

# Commands
- `stat unit`
- `stat DrawCount`
- `stat SceneRendering`
- `stat ShadowRendering`
- `ShowFlag.ShadowFrustums`
- `r.MeshDrawCommands.DynamicInstancing`

# Notes

## Static Meshes
It seems that even if set as dynamic, static meshes using the same mesh and materials are batched together.

## Text Render
Each Text Render Component adds a draw call, they aren't batched.


# Examples

## Example A01
- In this scene there is 1 dynamic directional light and 4 movable cubes.
- All cubes uses the same mesh using one material.
- 2 cubes uses a different materials.
- 2 cubes shares the same material.

We get 4 Mesh draw calls because of 4 Basepass draw calls (1 per different material) + 1 ShadowDepths draw call.

![[Pasted image 20261218094311.png]]

## Example A02
- In this scene there is 1 dynamic directional light and 4 movable meshes.
- All cubes uses the same mesh using one material. The cone is a different mesh using one material as well.
- The 3 cubes uses a different materials.
- The cones shares the same material.

We get 12 Mesh draw calls because of 4 Basepass draw calls (1 per different material + different mesh) + 8 ShadowDepths draw call.

![[Pasted image 20261218100830.png]]

## Example B01
- In this scene there is 1 dynamic point light and 2 movable meshes.
- There is 2 different meshes.
	- The white cube has 1 section using the white material.
	- The deformed cube has 2 section, using 2 different materials.

We get 3 Mesh draw calls because of 3 Basepass draw calls (1 per different material + different mesh).

Details:
- Cube: 1 material
- Deformed cube: 2 materials

![[Pasted image 20261218104530.png]]


**Important note:**
Even with the same material, 2 sections of a mesh will always count as 2 draw calls. So it is more accurate to count sections instead of materials.

![[Pasted image 20261218105824.png|207]]


Same scene but we added the same meshes with the same materials. Still 4 draw calls.

![[Pasted image 20261218105223.png|444]]


Here we added a new mesh (sphere) using the same white material than the cube. We have 4 draw calls (Cube: 1, Sphere: 1, Deformed cube: 2).

![[Pasted image 20261218105355.png|374]]


If we use new materials on the sphere and cube mesh we are increasing the draw count. We have 6 draw calls (Deformed cube: 2, Cube (White): 1, Cube (Red): 1, Sphere (White): 1, Sphere (Red): 1).

![[Pasted image 20261218105605.png|425]]