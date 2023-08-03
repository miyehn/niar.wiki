## todo: physically correct lighting units

(just moved to blender 3.6)

currently it relies on blender's export option `export_import_convert_lighting_mode='RAW'` to have reasonable exposure (see scripts/blender/addons/blender_tools.py)

should get back to 'SPEC' at some point, and also work out sky atmosphere exposure math.

[blender lighting units conversion commit](https://projects.blender.org/blender/blender-addons/commit/9d903a93f03b)

[export options list](https://docs.blender.org/api/current/bpy.ops.export_scene.html)

[article on physical lighting units](https://www.realtimerendering.com/blog/physical-units-for-lights/)

[frostbite moving to pbr 3.0](https://seblagarde.files.wordpress.com/2015/07/course_notes_moving_frostbite_to_pbr_v32.pdf)

## shader compile & debug pipeline

shader pdb files
* do I really need to rewrite all the shaders in hlsl so I can [debug them](https://renderdoc.org/docs/how/how_shader_debug_info.html)...

shader re-compile should ignore unchaged files

shader as an asset & hot reload

## todo: volume materials

## blender tips

in preferences -> file paths -> script directories, add `path/to/niar/scripts/blender` to have blender_tools.py as an addon

F4 to switch to camera view; view (above my addon) -> view lock -> lock camera to view