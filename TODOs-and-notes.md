## verify: physically correct lighting units

[blender lighting units conversion commit](https://projects.blender.org/blender/blender-addons/commit/9d903a93f03b)

[export options list](https://docs.blender.org/api/current/bpy.ops.export_scene.html)

[article on physical lighting units](https://www.realtimerendering.com/blog/physical-units-for-lights/)

[frostbite moving to pbr 3.0](https://seblagarde.files.wordpress.com/2015/07/course_notes_moving_frostbite_to_pbr_v32.pdf)

## shader compile & debug pipeline

shader pdb files: way to debug? PIX? nsight?

remove renderdoc

## other ideas

either get static linking to work or remove static linking option

optimize for scene loading time

cleanup duplicate cpp/shader defines: define once in cpp and pass to shader as macros?

TAA (note from claude): Only the camera's previous matrices are tracked. There is no per-object previous model matrix, so moving objects would get camera-only motion.

GI temporal accumulation currently clamps to nearest single pixel when sampling history data, because samples count can't be bilinear-filtered, and using bilinear-filtered depth for validity check can be weird. Consider manual bilinear filtering at some point.

Blender tooling: less janky export script? Also extend the addon to be able to tag scene objects and materials to carry custom pre-defined properties