# Your own geometry

`gpu` is `client.gpu()` — script-owned vertex formats, meshes, pipelines and draws recorded into the frame of the running render event. Vertex positions are relative to the camera, depth is reversed-Z, and every type on this page is API 2.

```kotlin
val tri = shader("tri", """
    #version 330
    #extension GL_ARB_separate_shader_objects : require
    layout(location = 0) in vec4 v_color;
    layout(location = 0) out vec4 out_color;
    void main() { out_color = v_color; }
""", """
    #version 330
    #extension GL_ARB_separate_shader_objects : require
    layout(std140) uniform Projection { mat4 ProjMat; };
    layout(std140) uniform View { mat4 ViewMat; };
    layout(location = 0) in vec3 pos;
    layout(location = 1) in vec4 color;
    layout(location = 0) out vec4 v_color;
    void main() {
        gl_Position = ProjMat * ViewMat * vec4(pos, 1.0);
        v_color = color.bgra;
    }
""").uniform("Projection").uniform("View")

val format = gpu.format(VertexAttribute.floats("pos", 3), VertexAttribute.color("color"))
val mesh = gpu.indexedMesh(format)
val pipeline = gpu.pipeline(tri, DrawMode.TRIANGLES, BlendMode.ALPHA, DepthMode.TEST)
val pass = gpu.renderType(pipeline, mesh)

on<Render3DEvent> {
    val verts = mesh.verts()
    val base = verts.putVec3(0f, 0f, -2f).putColor(Colors.RED).next()
    verts.putVec3(1f, 0f, -2f).putColor(Colors.GREEN).next()
    verts.putVec3(0f, 1f, -2f).putColor(Colors.BLUE).next()
    mesh.idx()?.putTriangle(base, base + 1, base + 2)
    pass.draw()
}
```

## The factory

| Method | Type | Description |
|---|---|---|
| `gpu.format(attributes...)` | `VertexFormat` | interleaved per-vertex layout (API 11) (throws `IllegalArgumentException` below 1 or above 16 attributes) |
| `gpu.instanceFormat(attributes...)` | `VertexFormat` | interleaved layout advancing once per instance (API 11) (throws `IllegalArgumentException` below 1 or above 16 attributes) |
| `gpu.mesh(format)` | `Mesh` | non-indexed mesh, 1024-byte initial vertex buffer (throws `IllegalArgumentException` on a foreign format) |
| `gpu.indexedMesh(format)` | `Mesh` | mesh with an index buffer, 1024 bytes each |
| `gpu.pipeline(shader, drawMode, blend, depth)` | `Pipeline` | culling disabled |
| `gpu.pipeline(shader, drawMode, blend, depth, cull)` | `Pipeline` | nulls default to `TRIANGLES`/`ALPHA`/`OFF` (throws `IllegalArgumentException` on a foreign shader) |
| `gpu.renderType(pipeline, mesh)` | `RenderType` | per-vertex draw pairing (API 11) (throws `IllegalArgumentException` on an `instanceFormat` mesh) |
| `gpu.instancedRenderType(pipeline, mesh, verticesPerInstance)` | `RenderType` | each written vertex is one instance of `verticesPerInstance` shader-expanded vertices (API 11) (throws `IllegalArgumentException` unless the mesh is a non-indexed `instanceFormat` one and `verticesPerInstance` is 1 or more) |

Every method throws `IllegalStateException` once the script session is closed. Meshes, pipelines and render types are tracked resources; formats are not.

## The vertex format

| Method | Type | Description |
|---|---|---|
| `VertexAttribute(name, count, type)` | `VertexAttribute` | canonical constructor (API 11) |
| `attribute.name()` | `String` | name of the vertex shader input it feeds (API 11) |
| `attribute.count()` | `int` | component count, 1 to 4 |
| `attribute.type()` | `AttributeType` | component type |
| `VertexAttribute.floats(name, count)` | `VertexAttribute` | static, `count` floats (API 11) |
| `VertexAttribute.ints(name, count)` | `VertexAttribute` | static, `count` signed ints (API 11) |
| `VertexAttribute.color(name)` | `VertexAttribute` | static, 4 normalized unsigned bytes (API 11) |

`gpu.format` and `gpu.instanceFormat` throw `IllegalArgumentException` on a blank or repeated name, a null type or a count outside 1..4.

### AttributeType

| Constant | Description |
|---|---|
| `AttributeType.FLOAT` | 32-bit float components, `float` to `vec4` |
| `AttributeType.INT` | 32-bit signed integer components, `int` to `ivec4` |
| `AttributeType.UNSIGNED_BYTE` | 4 normalized bytes regardless of the declared count, `vec4` |

### The format itself

| Method | Type | Description |
|---|---|---|
| `format.stride()` | `int` | bytes per vertex |
| `format.attributeCount()` | `int` | attributes in the layout |

Attributes reach the vertex shader input of the same name; the location comes from the shader (API 11).

## Writing vertices

| Method | Type | Description |
|---|---|---|
| `mesh.format()` | `VertexFormat` | the format the mesh was created with |
| `mesh.verts()` | `VertexWriter` | vertex writer (throws `IllegalStateException` when the mesh is closed) |
| `mesh.idx()` | `IndexWriter?` | index writer, null on a non-indexed mesh |
| `mesh.indexed()` | `boolean` | true when created by `gpu.indexedMesh` |
| `mesh.clear()` | `void` | resets both writers |

Meshes live in CPU memory and can be written from any thread (API 11). `draw()` copies both writers into the frame and empties them whether it recorded or not, so each frame writes its geometry from scratch.
A mesh holding other than `vertexCount() * stride()` bytes throws `IllegalStateException` at `draw()`.

### The vertex writer

| Method | Type | Description |
|---|---|---|
| `verts.putFloat(value)` | `VertexWriter` | writes 4 bytes |
| `verts.putInt(value)` | `VertexWriter` | writes 4 bytes |
| `verts.putVec2(x, y)` | `VertexWriter` | writes two floats, identical to `putUv` |
| `verts.putVec3(x, y, z)` | `VertexWriter` | writes three floats |
| `verts.putVec3(position)` | `VertexWriter` | same from a [`Vec`](../game/math.md), components cast to float |
| `verts.putUv(u, v)` | `VertexWriter` | writes two floats |
| `verts.putColor(argb)` | `VertexWriter` | writes the ARGB int; reaches GLSL as BGRA |
| `verts.next()` | `int` | ends the vertex, returns its 0-based index (throws `IllegalStateException` at 1048576 vertices) |
| `verts.vertexCount()` | `int` | vertices finished so far, 0 when the mesh is closed |

## Indices

| Method | Type | Description |
|---|---|---|
| `idx.put(index)` | `IndexWriter` | appends one vertex index (throws `IllegalStateException` at 4194304 indices) |
| `idx.putTriangle(a, b, c)` | `IndexWriter` | appends three indices |
| `idx.putQuad(a, b, c, d)` | `IndexWriter` | appends triangles `(a, b, c)` and `(a, c, d)` |
| `idx.indexCount()` | `int` | indices written so far, 0 when the mesh is closed |

An indexed mesh draws its vertices in index order, the same primitives as an index buffer (API 11).

## The pipeline

| Method | Type | Description |
|---|---|---|
| `pipeline.shader()` | `Shader` | the shader this pipeline draws with — [Shaders](shaders.md) |
| `pipeline.drawMode()` | `DrawMode` | primitive topology |

One GPU pipeline is built per vertex format the pipeline is drawn with, and compiles at its first draw (API 11).

### DrawMode

| Constant | Description |
|---|---|
| `DrawMode.TRIANGLES` | 26.4 `TRIANGLES`, also the fallback for a null mode (API 11) |
| `DrawMode.TRIANGLE_STRIP` | 26.4 `TRIANGLE_STRIP` (API 11) |
| `DrawMode.TRIANGLE_FAN` | 26.4 `TRIANGLE_FAN` (API 11) |
| `DrawMode.LINES` | 26.4 `DEBUG_LINES`, 1-pixel lines (API 11) |
| `DrawMode.LINE_STRIP` | 26.4 `DEBUG_LINE_STRIP`, 1-pixel lines (API 11) |
| `DrawMode.POINTS` | 26.4 `POINTS`, size from `gl_PointSize`, which the vertex stage must write (API 11) |

### BlendMode

| Constant | Description |
|---|---|
| `BlendMode.OFF` | blending disabled |
| `BlendMode.ALPHA` | `SRC_ALPHA, ONE_MINUS_SRC_ALPHA` on colour, `ONE, ZERO` on alpha, the fallback for a null mode |
| `BlendMode.PREMULTIPLIED` | `ONE, ONE_MINUS_SRC_ALPHA` on colour and alpha |
| `BlendMode.ADDITIVE` | `SRC_ALPHA, ONE` on colour and alpha |
| `BlendMode.INVERT` | `ONE_MINUS_DST_COLOR, ONE_MINUS_SRC_COLOR` on colour, `ONE, ZERO` on alpha, the blend of the vanilla crosshair (API 7) |

### DepthMode

| Constant | Description |
|---|---|
| `DepthMode.OFF` | depth test off, depth write off, the fallback for a null mode |
| `DepthMode.TEST` | passes where the fragment depth is greater than or equal to the stored one, no write (API 11) |
| `DepthMode.TEST_AND_WRITE` | same test, writes the fragment depth (API 11) |

Depth is reversed-Z: near is 1, far is 0. In `Render3DEvent` the depth holds the world; in `Render2DEvent` it starts at 0.

## Drawing

| Method | Type | Description |
|---|---|---|
| `pass.pipeline()` | `Pipeline` | the pipeline used |
| `pass.mesh()` | `Mesh` | the mesh used |
| `pass.draw()` | `boolean` | records one draw into the main target of the running render event, true when recorded (API 11) (no effect: called outside `Render2DEvent`/`Render3DEvent`/`ScreenRenderEvent`) (throws `IllegalStateException` when the render type or mesh is closed, or an index is past the written vertices) |

`draw()` returns false without drawing while the mesh is empty, the pipeline compiles or failed, or a declared block or sampler of the shader has no value.
A draw in `Render3DEvent` lands after the world; in `Render2DEvent` and `ScreenRenderEvent` it lands under the `render` commands of the same frame, the latter above screens. The shader's declared blocks are snapshotted at the call.

## Limits

| Limit | Value |
|---|---|
| live gpu resources per script | 64 meshes, pipelines and render types together |
| attributes per vertex format | 16 |
| vertices per mesh | 1 048 576 |
| indices per mesh | 4 194 304 |
| uniform blocks per shader | 11 (API 11) |
| samplers per shader | 12 (API 11) |
| bytes per uniform block | 16384 (API 11) |
| embedded font or PNG | 8 MiB |

The exception each limit throws: [Sandbox and limits](../extras/limits.md#resource-limits).
