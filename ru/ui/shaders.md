# Шейдеры

`client.shaders().compile(name, fragmentSource)` — или короткая форма `shader(...)` на верхнем уровне — регистрирует GLSL-программу на диалекте Minecraft 26.4, объявляет её uniform-блоки и сэмплеры и хранит их значения, пока отрисовка их не запишет; рисуют через [`render.shader(...)`](render-2d.md) или [пайплайн `gpu`](gpu.md).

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
    // цвет и альфа свечения
    glow.set("Glow") { it.putVec4(0.35f, 0.78f, 1.0f, 0.6f) }
    e.render().shader(glow, 8f, 8f, 160f, 40f)
}
```

## Компиляция

| Метод | Тип | Описание |
| --- | --- | --- |
| `shader(name, fragmentSource, vertexSource)` | `Shader` | короткая форма на верхнем уровне, `vertexSource` по умолчанию null |
| `client.shaders().compile(name, fragmentSource)` | `Shader` | только фрагментная стадия, вершинная — встроенная (API 11) (бросает `IllegalArgumentException` на пустом `fragmentSource`) |
| `client.shaders().compile(name, fragmentSource, vertexSource)` | `Shader` | null или пустой `vertexSource` — берётся встроенная стадия (бросает `IllegalStateException`, когда сессия скрипта закрыта) |

Сборка начинается с первой отрисовки и идёт не на рендер-потоке; пока она не закончится, а это несколько кадров, отрисовки пропускаются (API 11).
Неудачная сборка пишется в консоль скрипта один раз на каждое сообщение, а все шейдеры уничтожаются при закрытии сессии скрипта.

## Диалект

| Конструкция | Описание |
| --- | --- |
| `#version 330` | первая строка обеих стадий, компилируется в SPIR-V для Vulkan и OpenGL (API 11) |
| `#extension GL_ARB_separate_shader_objects : require` | вторая строка обеих стадий (API 11) |
| `layout(location = N) in` / `out` | на каждом входе и выходе; выходы вершинной стадии встречаются со входами фрагментной по location (API 11) |
| `layout(std140) uniform Name { ... };` | единственная форма униформ, кроме сэмплеров, объявляется через `uniform(Name)` (API 11) |
| `uniform sampler2D name;` | текстура, объявляется через `sampler(name)` (API 11) |
| `gl_VertexIndex` | номер вершины; `gl_VertexID` не компилируется (API 11) |
| входы вершинной стадии | сопоставляются с [форматом вершины](gpu.md) по имени атрибута (API 11) |
| глубина | reversed-Z: ближняя плоскость 1, дальняя 0 (API 11) |

Одиночные `uniform float x;`, входы и выходы без location и `gl_VertexID` не компилируются; текст компилятора лежит в `error()`.

## Проверить сборку

| Метод | Тип | Описание |
| --- | --- | --- |
| `name()` | `String` | имя, переданное в `compile` |
| `ready()` | `boolean` | true, когда собрался хоть один пайплайн этого шейдера, false до первой отрисовки и после уничтожения (API 11) |
| `error()` | `String?` | сообщение компилятора последнего упавшего пайплайна, `vertex`/`fragment` вместо id шейдера, null до падения (API 11) |

## Объявить блоки и сэмплеры

| Метод | Тип | Описание |
| --- | --- | --- |
| `uniform(block)` | `Shader` | объявляет std140 uniform-блок по его имени в GLSL (API 11) (бросает `IllegalStateException` после первой отрисовки или сверх 11 блоков) |
| `sampler(name)` | `Shader` | объявляет `sampler2D` по его имени в GLSL (API 11) (бросает `IllegalStateException` после первой отрисовки или сверх 12 сэмплеров) |

Оба бросают `IllegalArgumentException` на имени, которое не идентификатор GLSL или уже объявлено.
У каждого объявленного блока и сэмплера должно быть значение, иначе отрисовка пропускается.

## Uniform-блоки

| Метод | Тип | Описание |
| --- | --- | --- |
| `set(block, writer)` | `Shader` | сразу вызывает `writer` и сохраняет записанные байты как значение блока (API 11) (бросает `IllegalArgumentException` на необъявленном блоке, пустой записи или больше 16384 байт) |

### UniformWriter

| Метод | Тип | Описание |
| --- | --- | --- |
| `putFloat(value)` | `UniformWriter` | `float`, выравнивание 4 байта (API 11) |
| `putInt(value)` | `UniformWriter` | `int`, выравнивание 4 байта (API 11) |
| `putVec2(x, y)` | `UniformWriter` | `vec2`, выравнивание 8 байт (API 11) |
| `putVec3(x, y, z)` | `UniformWriter` | `vec3`, выравнивание 16 байт (API 11) |
| `putVec4(x, y, z, w)` | `UniformWriter` | `vec4`, выравнивание 16 байт (API 11) |
| `putIVec2(x, y)` | `UniformWriter` | `ivec2`, выравнивание 8 байт (API 11) |
| `putIVec3(x, y, z)` | `UniformWriter` | `ivec3`, выравнивание 16 байт (API 11) |
| `putIVec4(x, y, z, w)` | `UniformWriter` | `ivec4`, выравнивание 16 байт (API 11) |
| `putMat4(columnMajor)` | `UniformWriter` | `mat4` из 16 float по столбцам, выравнивание 16 байт (API 11) (бросает `IllegalArgumentException`, если не ровно 16 float) |
| `align(bytes)` | `UniformWriter` | пропускает до ближайшего кратного `bytes` (API 11) (бросает `IllegalArgumentException` меньше 1) |

Члены пишутся в порядке их объявления в GLSL; каждый `put` выравнивает по правилам std140 для своего типа, а сохранённый размер округляется вверх до 16 байт.
Элементы массивов и члены структур в std140 выровнены по 16 байт: перед каждым — `align(16)`.

## Текстуры

| Метод | Тип | Описание |
| --- | --- | --- |
| `set(sampler, texture)` | `Shader` | привязывает текстуру к объявленному сэмплеру, `NEAREST` и `CLAMP` (API 11) (бросает `IllegalArgumentException` на необъявленном сэмплере) |
| `set(sampler, texture, filter, wrap)` | `Shader` | то же с этими фильтром и повтором, на любом пути отрисовки (API 11) |

null или чужой `Texture` убирает значение сэмплера; текстура, которая ещё не загружена, пропускает отрисовку. Хэндлы `Texture` берутся из [`client.textures()`](render-2d.md).

### TextureFilter

| Константа | Описание |
| --- | --- |
| `TextureFilter.NEAREST` | ближайший тексель при уменьшении и увеличении |
| `TextureFilter.LINEAR` | билинейная выборка при уменьшении и увеличении |

### TextureWrap

| Константа | Описание |
| --- | --- |
| `TextureWrap.CLAMP` | прижатие к краю по u и v |
| `TextureWrap.REPEAT` | повтор по u и v |

## Блоки, которые заполняет клиент

| Блок | Описание |
| --- | --- |
| `ScriptQuad` | заполняет `render.shader` на каждом кваде; под `gpu` со встроенной вершинной стадией его `set` делаешь ты (API 11) |
| `Projection` | `mat4` проекции кадра, reversed-Z; объявляй, но не делай `set` (API 11) |
| `View` | `mat4` поворота камеры кадра, позиции относительно камеры; объявляй, но не делай `set` (API 11) |

`render.shader` и встроенная вершинная стадия объявляют `ScriptQuad` сами; `Projection` и `View` в обоих событиях рендера — это камера мира.

## Встроенный вершинный шейдер

Берётся всегда, когда `vertexSource` равен null или пуст.

### Атрибуты

| Атрибут | Тип | Описание |
| --- | --- | --- |
| `pos` | `vec3` | location 0, позиция угла в пикселях цели, начало слева сверху, z — ноль |
| `uv` | `vec2` | location 1, UV по нарисованному прямоугольнику, 0..1 |
| `color` | `vec4` | location 2, цвет вершины в порядке BGRA |

### Выходы

| Выход | Тип | Описание |
| --- | --- | --- |
| `in_pos` | `vec4` | location 0, `u_projection * u_view * vec4(pos, 1.0)` (API 11) |
| `in_screen_pos` | `vec2` | location 1, `pos.xy`, пиксели цели (API 11) |
| `in_uv` | `vec2` | location 2, `uv`, 0..1 по прямоугольнику (API 11) |
| `in_color` | `vec4` | location 3, `color.bgra`, то есть RGBA (API 11) |

### ScriptQuad

| Член | Тип | Описание |
| --- | --- | --- |
| `u_projection` | `mat4` | ортопроекция на цель в пикселях, начало слева сверху |
| `u_view` | `mat4` | единичная матрица |
| `u_rect` | `vec4` | x, y, ширина и высота, переданные в `render.shader` |
| `u_resolution` | `vec2` | ширина и высота цели в пикселях |
| `u_time` | `float` | монотонные секунды с инициализации класса |

Фрагментная стадия читает выходы по location из таблицы выше и объявляет `ScriptQuad` ровно как ниже, чтобы читать его члены.

Стадия целиком:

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
