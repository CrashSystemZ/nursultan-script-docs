# Shaders

`client.shaders().compile(name, fragmentSource)` — or the top-level `shader(...)` shorthand — registers a GLSL program in the Minecraft 26.4 dialect, declares its uniform blocks and samplers, and holds their values until a draw records them; drawing is [`render.shader(...)`](render-2d.md) or a [`gpu` pipeline](gpu.md).

```kotlin
val glow = shader("glow", """
    #version 330
    #extension GL_ARB_separate_shader_objects : require

    layout(location = 2) in vec2 in_uv;
    layout(location = 0) out vec4 out_color;

    layout(std140) uniform ScriptQuad {
        mat4 u_projection;
        mat4 u_view;
        vec4 u_rect;
        vec2 u_resolution;
        float u_time;
    };

    layout(std140) uniform Glow {
        vec4 u_color;
    };

    void main() {
        out_color = vec4(u_color.rgb, u_color.a * (0.5 + 0.5 * sin(u_time * 2.0)));
    }
""").uniform("Glow")

on<Render2DEvent> { e ->
    // glow colour and alpha
    glow.set("Glow") { it.putVec4(0.35f, 0.78f, 1.0f, 0.6f) }
    e.render().shader(glow, 8f, 8f, 160f, 40f)
}
```

## Compiling

| Method | Type | Description |
| --- | --- | --- |
| `shader(name, fragmentSource, vertexSource)` | `Shader` | top-level shorthand, `vertexSource` defaults to null |
| `client.shaders().compile(name, fragmentSource)` | `Shader` | fragment stage only, built-in vertex stage (API 11) (throws `IllegalArgumentException` on a blank `fragmentSource`) |
| `client.shaders().compile(name, fragmentSource, vertexSource)` | `Shader` | null or blank `vertexSource` falls back to the built-in stage (throws `IllegalStateException` when the script session is closed) |

Compilation starts at the first draw and runs off the render thread; draws are skipped until it is done, a few frames later (API 11).
A failed compile is logged to the script console once per message, and every shader is disposed when the script session closes.

## The dialect

| Construct | Description |
| --- | --- |
| `#version 330` | first line of both stages, compiled to SPIR-V for Vulkan and OpenGL (API 11) |
| `#extension GL_ARB_separate_shader_objects : require` | second line of both stages (API 11) |
| `layout(location = N) in` / `out` | on every input and output; vertex outputs meet fragment inputs by location (API 11) |
| `layout(std140) uniform Name { ... };` | the only form of non-sampler uniforms, declared with `uniform(Name)` (API 11) |
| `uniform sampler2D name;` | a texture, declared with `sampler(name)` (API 11) |
| `gl_VertexIndex` | vertex index; `gl_VertexID` does not compile (API 11) |
| vertex inputs | matched to the [vertex format](gpu.md) by attribute name (API 11) |
| depth | reversed-Z: near is 1, far is 0 (API 11) |

Loose `uniform float x;` declarations, inputs and outputs without a location and `gl_VertexID` fail to compile; `error()` carries the compiler's message.

## Checking it built

| Method | Type | Description |
| --- | --- | --- |
| `name()` | `String` | name passed to `compile` |
| `ready()` | `boolean` | true once a pipeline of this shader has compiled, false before the first draw and after disposal (API 11) |
| `error()` | `String?` | compiler message of the last failed pipeline, `vertex`/`fragment` in place of the shader id, null before a failure (API 11) |

## Declaring blocks and samplers

| Method | Type | Description |
| --- | --- | --- |
| `uniform(block)` | `Shader` | declares a std140 uniform block by its GLSL name (API 11) (throws `IllegalStateException` after the first draw or past 11 blocks) |
| `sampler(name)` | `Shader` | declares a `sampler2D` by its GLSL name (API 11) (throws `IllegalStateException` after the first draw or past 12 samplers) |

Both throw `IllegalArgumentException` on a name that is not a GLSL identifier or is already declared.
Every declared block and sampler must have a value, or the draw is skipped.

## Uniform blocks

| Method | Type | Description |
| --- | --- | --- |
| `set(block, writer)` | `Shader` | runs `writer` now and stores the bytes it wrote as the block's value (API 11) (throws `IllegalArgumentException` on an undeclared block, an empty write or more than 16384 bytes) |

### UniformWriter

| Method | Type | Description |
| --- | --- | --- |
| `putFloat(value)` | `UniformWriter` | `float`, 4-byte aligned (API 11) |
| `putInt(value)` | `UniformWriter` | `int`, 4-byte aligned (API 11) |
| `putVec2(x, y)` | `UniformWriter` | `vec2`, 8-byte aligned (API 11) |
| `putVec3(x, y, z)` | `UniformWriter` | `vec3`, 16-byte aligned (API 11) |
| `putVec4(x, y, z, w)` | `UniformWriter` | `vec4`, 16-byte aligned (API 11) |
| `putIVec2(x, y)` | `UniformWriter` | `ivec2`, 8-byte aligned (API 11) |
| `putIVec3(x, y, z)` | `UniformWriter` | `ivec3`, 16-byte aligned (API 11) |
| `putIVec4(x, y, z, w)` | `UniformWriter` | `ivec4`, 16-byte aligned (API 11) |
| `putMat4(columnMajor)` | `UniformWriter` | `mat4` from 16 floats, column-major, 16-byte aligned (API 11) (throws `IllegalArgumentException` unless exactly 16 floats) |
| `align(bytes)` | `UniformWriter` | skips to the next multiple of `bytes` (API 11) (throws `IllegalArgumentException` below 1) |

Members are written in their GLSL declaration order; every `put` applies the std140 alignment of its type, and the stored size is rounded up to 16 bytes.
Array elements and struct members are 16-byte aligned in std140: `align(16)` before each.

## Textures

| Method | Type | Description |
| --- | --- | --- |
| `set(sampler, texture)` | `Shader` | binds a texture to a declared sampler, `NEAREST` and `CLAMP` (API 11) (throws `IllegalArgumentException` on an undeclared sampler) |
| `set(sampler, texture, filter, wrap)` | `Shader` | same with this filter and wrap, on every draw path (API 11) |

A null or non-script `Texture` removes the sampler's value; a texture that is not uploaded yet skips the draw. `Texture` handles come from [`client.textures()`](render-2d.md).

### TextureFilter

| Constant | Description |
| --- | --- |
| `TextureFilter.NEAREST` | nearest texel for minification and magnification |
| `TextureFilter.LINEAR` | bilinear for minification and magnification |

### TextureWrap

| Constant | Description |
| --- | --- |
| `TextureWrap.CLAMP` | clamp to edge on u and v |
| `TextureWrap.REPEAT` | repeat on u and v |

## Blocks the client fills

| Block | Description |
| --- | --- |
| `ScriptQuad` | filled by `render.shader` on every quad; under `gpu` with the built-in vertex stage yours to `set` (API 11) |
| `Projection` | `mat4` projection of the frame, reversed-Z; declare it, never `set` it (API 11) |
| `View` | `mat4` camera rotation of the frame, positions camera-relative; declare it, never `set` it (API 11) |

`render.shader` and the built-in vertex stage declare `ScriptQuad` themselves; `Projection` and `View` are the world camera's in both render events.

## The built-in vertex stage

Used whenever `vertexSource` is null or blank.

### Attributes

| Attribute | Type | Description |
| --- | --- | --- |
| `pos` | `vec3` | location 0, corner position in target pixels, top-left origin, z is 0 |
| `uv` | `vec2` | location 1, UV across the drawn rect, 0..1 |
| `color` | `vec4` | location 2, vertex colour in BGRA order |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `in_pos` | `vec4` | location 0, `u_projection * u_view * vec4(pos, 1.0)` (API 11) |
| `in_screen_pos` | `vec2` | location 1, `pos.xy`, target pixels (API 11) |
| `in_uv` | `vec2` | location 2, `uv`, 0..1 across the rect (API 11) |
| `in_color` | `vec4` | location 3, `color.bgra`, i.e. RGBA (API 11) |

### ScriptQuad

| Member | Type | Description |
| --- | --- | --- |
| `u_projection` | `mat4` | ortho over the target in pixels, top-left origin |
| `u_view` | `mat4` | identity matrix |
| `u_rect` | `vec4` | x, y, width and height passed to `render.shader` |
| `u_resolution` | `vec2` | target width and height in pixels |
| `u_time` | `float` | monotonic seconds since class init |

The fragment stage reads the outputs at the locations above and declares `ScriptQuad` exactly as below to read its members.

The stage in full:

```glsl
#version 330
#extension GL_ARB_separate_shader_objects : require

layout(location = 0) in vec3 pos;
layout(location = 1) in vec2 uv;
layout(location = 2) in vec4 color;

layout(std140) uniform ScriptQuad {
    mat4 u_projection;
    mat4 u_view;
    vec4 u_rect;
    vec2 u_resolution;
    float u_time;
};

layout(location = 0) out vec4 in_pos;
layout(location = 1) out vec2 in_screen_pos;
layout(location = 2) out vec2 in_uv;
layout(location = 3) out vec4 in_color;

void main() {
    in_uv = uv;
    in_screen_pos = pos.xy;
    in_pos = u_projection * u_view * vec4(pos, 1.0);
    gl_Position = in_pos;
    in_color = color.bgra;
}
```
