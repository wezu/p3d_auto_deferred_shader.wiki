# class DeferredRenderer #
**DeferredRenderer**(preset='medium', filter_setup=None, shading_setup=None, scene_mask=1, light_mask=2)

DeferredRenderer is a singelton class that takes care of rendering
It installs itself in the buildins, it also creates a deferred_render and forward_render nodes.

**add_cone_light**(self, color, pos=(0, 0, 0), hpr=(0, 0, 0), radius=1.0, fov=45.0, shadow_size=0.0)

Creates a spotlight, use the ConeLight class, not this function!

**add_filter**(self, shader_name, inputs, name=None, size_factor=1.0, clear_color=None, translate_tex_name=None, define=None)

Creates and adds filter stage to the filter stage dicts:
the created buffer is put in self.filter_buff[name]
the created fullscreen quad is put in self.filter_quad[name]
the created fullscreen texture is put in self.filter_tex[name]

**add_point_light**(self, color, model='volume/sphere', pos=(0, 0, 0), radius=1.0, shadow_size=0)

Creates a omni (point) light,use the SphereLight class to create lights!!!

**get_filter_define**(self, stage_name, name)

Returns the current value of a shader pre-processor define for a given filter stage

**get_filter_input**(self, stage_name, name)

Returns the shader input from a given stage

**reload_filter**(self, stage_name)

Reloads the shader and inputs of a given filter stage

**reset_filters**(self, filter_setup)

Remove all filters and creates a new filter list using the given filter_setup (dict)

**set_directional_light**(self, color, direction, shadow_size=0)

Sets value for a directional light, use the SceneLight class to set the lights!

**set_filter_define**(self, stage_name, name, value)

Sets a define value for the shader pre-processor for a given filter stage, the shader for that filter stage gets reloaded, so no need to call reload_filter()

**set_filter_input**(self, stage_name, name, value, modify_using=None)

Sets a shader input for a given filter stage.

modify_using - should be an operator, like operator.add if you want to change the value of an input based on the current value

# class SphereLight
**SphereLight**(self, color, pos, radius, shadow_size=0)

  Point (omni) light for the deferred renderer.
  Create a new SphereLight for each light you want to use,
  remember to keep a reference to the light instance
  the light will be removed by the garbage collector when it goes out of scope
  It is recomended to use properties to configure the light after creation eg.

  l=SphereLight(...)

  l.pos=Point3(...)

  l.color=(r,g,b)

  l.radius= 13


  **set_color**(self, color)
      Sets light color

  **set_pos**(self, *args)
      Sets light position,
      you can pass in a NodePath as the first argument to make the pos relative to that node

  **set_radius**(self, radius)
      Sets light radius

# class ConeLight
**ConeLight** (self, color, pos, radius, fov, hpr=None, look_at=None, shadow_size=0)

  Spot light for the deferred renderer.
  Create a new ConeLight for each light you want to use,
  remember to keep a reference to the light instance
  the light will be removed by the garbage collector when it goes out of scope
  You can set the hpr of the light by passing a node or position as the look_at argument
  It is recomended to use properties to configure the light after creation eg.

  l=ConeLight(...)

  l.pos=Point3(...)

  l.color=(r,g,b)

  l.radius= 13

  l.fov=45.0

  l.hpr=Point3(...)

  the lookAt() function can also be used to set a hpr in a different way

  **lookAt**(self, node_or_pos)
      Sets the hpr of the light so that it looks at the given node or pos

  **look_at**(self, node_or_pos)
      Sets the hpr of the light so that it looks at the given node or pos

  **setHpr**(self, hpr)
      Sets the HPR of a light

 **set_fov**(self, fov)
      Sets the Field of View (in degrees) of the light
      Angles above 120 deg are not recomended,
      Angles above 179 deg are not supported

  **set_pos**(self, *args)
      Sets light position,
      you can pass in a NodePath as the first argument to make the pos relative to that node

  **set_radius**(self, radius)
      Sets the radius (range) of the light

# class SceneLight

**SceneLight** (self, color=None, direction=None, main_light_name='main', shadow_size=0)
  Directional light(s) for the deferred renderer
  Because of the way directional lights are implemented (fullscreen quad),
  it's not very logical to have multiple SceneLights, but you can have multiple
  directional lights as part of one SceneLight instance.
  You can add and remove additional lights using add_light() and remove_light()
  This class curently has no properies access :(

  **add_light**(self, color, direction, name, shadow_size=0)
      Adds a directional light to this SceneLight

  **remove_light**(self, name=None)
      Removes a light from this SceneLight,
      if name is None, the 'main' light (created at init) is removed

  **set_color**(self, color, name=None)
      Sets light color

  **set_direction**(self, direction, name=None)
      Sets light direction