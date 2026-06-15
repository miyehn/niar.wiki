## verify: physically correct lighting units

[blender lighting units conversion commit](https://projects.blender.org/blender/blender-addons/commit/9d903a93f03b)

[export options list](https://docs.blender.org/api/current/bpy.ops.export_scene.html)

[article on physical lighting units](https://www.realtimerendering.com/blog/physical-units-for-lights/)

[frostbite moving to pbr 3.0](https://seblagarde.files.wordpress.com/2015/07/course_notes_moving_frostbite_to_pbr_v32.pdf)

## get rid of Debug.RTX entirely so all paths can assume it's true

## verify: sun light should multiply by atmosphere transmittance

## shader compile & debug pipeline

shader pdb files
* do I really need to rewrite all the shaders in hlsl so I can [debug them](https://renderdoc.org/docs/how/how_shader_debug_info.html)...

todo: try nsight? or maybe just PIX...

## other ideas

sky LUT updates can use passed-in `cmdbuf` to avoid doing immediate submits

is it possible to get rid of `SkyAtmosphereRender::get_descriptor_set_layout`