# Своя геометрия

`gpu` — это `client.gpu()`: свои форматы вершин, меши, пайплайны и отрисовки, которые записываются в кадр идущего события рендера. Координаты вершин задаются относительно камеры, глубина — reversed-Z, и всё на этой странице — API 2.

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

## Фабрика

| Метод | Тип | Описание |
|---|---|---|
| `gpu.format(attributes...)` | `VertexFormat` | чередующийся формат на вершину (API 11) (бросает `IllegalArgumentException` меньше 1 и больше 16 атрибутов) |
| `gpu.instanceFormat(attributes...)` | `VertexFormat` | чередующийся формат, который шагает раз на инстанс (API 11) (бросает `IllegalArgumentException` меньше 1 и больше 16 атрибутов) |
| `gpu.mesh(format)` | `Mesh` | меш без индексов, стартовый буфер 1024 байта (бросает `IllegalArgumentException` на чужом формате) |
| `gpu.indexedMesh(format)` | `Mesh` | меш с индексным буфером, по 1024 байта |
| `gpu.pipeline(shader, drawMode, blend, depth)` | `Pipeline` | отсечение граней выключено |
| `gpu.pipeline(shader, drawMode, blend, depth, cull)` | `Pipeline` | null заменяется на `TRIANGLES`/`ALPHA`/`OFF` (бросает `IllegalArgumentException` на чужом шейдере) |
| `gpu.renderType(pipeline, mesh)` | `RenderType` | связка для отрисовки по вершинам (API 11) (бросает `IllegalArgumentException` на меше с `instanceFormat`) |
| `gpu.instancedRenderType(pipeline, mesh, verticesPerInstance)` | `RenderType` | каждая записанная вершина — один инстанс из `verticesPerInstance` вершин, которые разворачивает шейдер (API 11) (бросает `IllegalArgumentException`, если меш не без индексов с `instanceFormat` или `verticesPerInstance` меньше 1) |

Каждый метод бросает `IllegalStateException` после закрытия сессии скрипта. Меши, пайплайны и render type'ы — учитываемые ресурсы, форматы — нет.

## Формат вершины

| Метод | Тип | Описание |
|---|---|---|
| `VertexAttribute(name, count, type)` | `VertexAttribute` | канонический конструктор (API 11) |
| `attribute.name()` | `String` | имя входа вершинного шейдера, который он кормит (API 11) |
| `attribute.count()` | `int` | количество компонент, от 1 до 4 |
| `attribute.type()` | `AttributeType` | тип компоненты |
| `VertexAttribute.floats(name, count)` | `VertexAttribute` | статический, `count` float'ов (API 11) |
| `VertexAttribute.ints(name, count)` | `VertexAttribute` | статический, `count` знаковых целых (API 11) |
| `VertexAttribute.color(name)` | `VertexAttribute` | статический, 4 нормализованных беззнаковых байта (API 11) |

`gpu.format` и `gpu.instanceFormat` бросают `IllegalArgumentException` на пустом или повторённом имени, null вместо типа и count вне 1..4.

### AttributeType

| Константа | Описание |
|---|---|
| `AttributeType.FLOAT` | 32-битные float-компоненты, от `float` до `vec4` |
| `AttributeType.INT` | 32-битные знаковые целые компоненты, от `int` до `ivec4` |
| `AttributeType.UNSIGNED_BYTE` | 4 нормализованных байта независимо от указанного count, `vec4` |

### Сам формат

| Метод | Тип | Описание |
|---|---|---|
| `format.stride()` | `int` | байт на вершину |
| `format.attributeCount()` | `int` | сколько атрибутов в формате |

Атрибут попадает во вход вершинного шейдера с тем же именем; location берётся из шейдера (API 11).

## Запись вершин

| Метод | Тип | Описание |
|---|---|---|
| `mesh.format()` | `VertexFormat` | формат, с которым создан меш |
| `mesh.verts()` | `VertexWriter` | писатель вершин (бросает `IllegalStateException`, когда меш закрыт) |
| `mesh.idx()` | `IndexWriter?` | писатель индексов, null у меша без индексов |
| `mesh.indexed()` | `boolean` | true, если создан через `gpu.indexedMesh` |
| `mesh.clear()` | `void` | сбрасывает оба писателя |

Меши живут в памяти CPU, писать в них можно с любого потока (API 11). `draw()` копирует оба писателя в кадр и очищает их, записал он отрисовку или нет, так что каждый кадр пишет геометрию заново.
Меш, в котором не ровно `vertexCount() * stride()` байт, бросает `IllegalStateException` на `draw()`.

### Писатель вершин

| Метод | Тип | Описание |
|---|---|---|
| `verts.putFloat(value)` | `VertexWriter` | пишет 4 байта |
| `verts.putInt(value)` | `VertexWriter` | пишет 4 байта |
| `verts.putVec2(x, y)` | `VertexWriter` | пишет два float'а, то же самое, что `putUv` |
| `verts.putVec3(x, y, z)` | `VertexWriter` | пишет три float'а |
| `verts.putVec3(position)` | `VertexWriter` | то же из [`Vec`](../game/math.md), компоненты приводятся к float |
| `verts.putUv(u, v)` | `VertexWriter` | пишет два float'а |
| `verts.putColor(argb)` | `VertexWriter` | пишет ARGB-число; в GLSL приходит как BGRA |
| `verts.next()` | `int` | закрывает вершину, возвращает её индекс с нуля (бросает `IllegalStateException` на 1048576 вершинах) |
| `verts.vertexCount()` | `int` | сколько вершин закрыто, 0 у закрытого меша |

## Индексы

| Метод | Тип | Описание |
|---|---|---|
| `idx.put(index)` | `IndexWriter` | добавляет один индекс вершины (бросает `IllegalStateException` на 4194304 индексах) |
| `idx.putTriangle(a, b, c)` | `IndexWriter` | добавляет три индекса |
| `idx.putQuad(a, b, c, d)` | `IndexWriter` | добавляет треугольники `(a, b, c)` и `(a, c, d)` |
| `idx.indexCount()` | `int` | сколько индексов записано, 0 у закрытого меша |

Меш с индексами рисует свои вершины в порядке индексов, примитивы те же, что с индексным буфером (API 11).

## Пайплайн

| Метод | Тип | Описание |
|---|---|---|
| `pipeline.shader()` | `Shader` | шейдер, которым рисует пайплайн — [Шейдеры](shaders.md) |
| `pipeline.drawMode()` | `DrawMode` | тип примитива |

На каждый формат вершины, с которым рисуют пайплайн, строится свой GPU-пайплайн; собирается он при первой отрисовке (API 11).

### DrawMode

| Константа | Описание |
|---|---|
| `DrawMode.TRIANGLES` | `TRIANGLES` из 26.4, а также замена для null (API 11) |
| `DrawMode.TRIANGLE_STRIP` | `TRIANGLE_STRIP` из 26.4 (API 11) |
| `DrawMode.TRIANGLE_FAN` | `TRIANGLE_FAN` из 26.4 (API 11) |
| `DrawMode.LINES` | `DEBUG_LINES` из 26.4, линии в 1 пиксель (API 11) |
| `DrawMode.LINE_STRIP` | `DEBUG_LINE_STRIP` из 26.4, линии в 1 пиксель (API 11) |
| `DrawMode.POINTS` | `POINTS` из 26.4, размер из `gl_PointSize`, его обязана писать вершинная стадия (API 11) |

### BlendMode

| Константа | Описание |
|---|---|
| `BlendMode.OFF` | смешивание выключено |
| `BlendMode.ALPHA` | `SRC_ALPHA, ONE_MINUS_SRC_ALPHA` по цвету, `ONE, ZERO` по альфе, замена для null |
| `BlendMode.PREMULTIPLIED` | `ONE, ONE_MINUS_SRC_ALPHA` по цвету и альфе |
| `BlendMode.ADDITIVE` | `SRC_ALPHA, ONE` по цвету и альфе |
| `BlendMode.INVERT` | `ONE_MINUS_DST_COLOR, ONE_MINUS_SRC_COLOR` по цвету, `ONE, ZERO` по альфе, смешивание ванильного прицела (API 7) |

### DepthMode

| Константа | Описание |
|---|---|
| `DepthMode.OFF` | тест глубины выключен, запись выключена, замена для null |
| `DepthMode.TEST` | проходит, где глубина фрагмента больше или равна записанной, без записи (API 11) |
| `DepthMode.TEST_AND_WRITE` | тот же тест, пишет глубину фрагмента (API 11) |

Глубина reversed-Z: ближняя плоскость 1, дальняя 0. В `Render3DEvent` в ней лежит мир, в `Render2DEvent` она начинается с 0.

## Отрисовка

| Метод | Тип | Описание |
|---|---|---|
| `pass.pipeline()` | `Pipeline` | используемый пайплайн |
| `pass.mesh()` | `Mesh` | используемый меш |
| `pass.draw()` | `boolean` | записывает одну отрисовку в основную цель идущего события рендера, true, если записал (API 11) (ничего не делает: вызван вне `Render2DEvent`/`Render3DEvent`/`ScreenRenderEvent`) (бросает `IllegalStateException`, когда render type или меш закрыт или индекс выходит за записанные вершины) |

`draw()` возвращает false и ничего не рисует, пока меш пуст, пайплайн собирается или не собрался, или у объявленного блока или сэмплера шейдера нет значения.
Отрисовка в `Render3DEvent` ложится после мира, в `Render2DEvent` и `ScreenRenderEvent` — под команды `render` того же кадра, вторая поверх экранов. Объявленные блоки шейдера снимаются снимком в момент вызова.

## Лимиты

| Лимит | Значение |
|---|---|
| живых gpu-ресурсов на скрипт | 64 меша, пайплайна и render type'а вместе |
| атрибутов на формат вершины | 16 |
| вершин в меше | 1 048 576 |
| индексов в меше | 4 194 304 |
| uniform-блоков на шейдер | 11 (API 11) |
| сэмплеров на шейдер | 12 (API 11) |
| байт в uniform-блоке | 16384 (API 11) |
| встроенный шрифт или PNG | 8 МиБ |

Что бросает каждый лимит: [Песочница и лимиты](../extras/limits.md#лимиты-ресурсов).
