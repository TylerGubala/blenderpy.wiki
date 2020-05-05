To enable gpu rendering, you must perform the steps specified in [this post](https://blender.stackexchange.com/a/156680)

To use the GPU, you must iterate over all your scenes and set up the cycles device as GPU:

```python
for scene in bpy.data.scenes:
     bpy.context.scene.render.engine = "CYCLES"
     bpy.data.scenes["Scene"].cycles.device = "GPU"
     bpy.context.scene.cycles.device = "GPU"
     scene.cycles.device = "GPU"
```