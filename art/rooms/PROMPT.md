# Как генерировать фоны комнат

Художник: модель `microsoft/mai-image-2.7-flash` через Pollinations (Nectar).
Платный баланс пуст (402), бесплатная модель работает. Другая бесплатная модель
`tongyi-mai/z-image-turbo` рисует больше как 3D-рендер — не подходит под мультяшный стиль.

ПРАВИЛЬНЫЙ СПОСОБ (исправлено 15.12.2026): передавать `width=1360, height=768` —эти числа кратны 16 и высота не меньше 768, модель выдаёт готовый широкоформатный кадр. Потом просто масштабировать до 1280×720. Никакой обрезки!
Старый способ с квадратом 1024×1024 и обрезкой сверху — НЕ годится: срезает двери и меняет ракурс. Образцы кабинета и гостиной сделаны им, но для новых комнат его не повторять.

## Общее задание (однаковое для всех комнат — менять только описание комнаты)

```
Game background plate for a 2D cartoon stealth game, one room interior.
STRICT SINGLE-POINT PERSPECTIVE: camera at standing eye height, looking straight at the far wall,
vanishing point exactly at the center of the far wall, left and right walls recede symmetrically
toward it, vertical edges stay vertical, no fisheye, no tilted camera, no wide-angle distortion,
no isometric view. Cutaway view: the wall closest to the camera is removed so the room is visible,
like a classic spy game, but modern clean cartoon art with thick clean outlines, flat warm colors
and soft cel shading. Flat illustration, NOT a 3D render. 16:9 wide composition.
THERE MUST BE 2 OR 3 DOORS: closed wooden doors built INTO the left and right side walls,
placed closer to the camera/front edges of those walls. If a third door appears, put it on the far
wall offset to one side, NEVER in the center of the far wall. Doors are part of the wall, not
freestanding, and they do not block the floor.
ALL furniture ONLY along the left wall, the right wall and the far wall.
The ENTIRE center and foreground floor must be completely EMPTY and unobstructed: no rug,
no furniture, no boxes, no objects in the middle, because a character must run through it freely.
No people, no characters, no text, no UI, no logos.
```

Negative prompt:
```
people, character, text, letters, UI, logo, clutter in center, furniture in middle of floor,
door in the center of the far wall, tilted camera, fisheye, wide-angle distortion, isometric,
top-down, 3d render
```

## Кабинет

```
Room: a study / home office. Walnut bookcases full of colorful books along the left and right walls,
dark wooden desk against the far wall with a small green banker lamp, framed portrait above the desk,
world map on the right wall, tall potted plant in the far left corner.
Warm brown, green and gold palette.
```
Файл: `room-study-doors-16x9.png` (старый вариант без дверей — `room-study-16x9.png`).

## Гостиная

```
Room: a cozy living room. Soft blue sofa along the left wall, low TV cabinet against the far wall,
brick fireplace with mantel on the right wall, floor lamp in the far right corner,
two small framed pictures on the far wall. Teal, cream and warm wood palette.
```
Файл: `room-living-doors-16x9.png` (старый вариант без дверей — `room-living-16x9.png`).

## Кухня

```
Room: a cozy home kitchen. Light cream wooden cabinets with a sink built into the left wall,
a small window above the sink, a stove with oven and a simple range hood against the far wall,
a tall cream refrigerator in the far right corner, open wooden shelves with plates, cups and jars
on the right wall. NO kitchen island, NO table, NO chairs anywhere in the middle.
Warm cream, soft yellow and light wood palette, simple warm tiled floor.
```
Файл: `room-kitchen-16x9.png` — переделан 15.12.2026 по правильному способу (1360×768,
без обрезки): все три двери полностью в кадре, потолок и пол видны. Старый обрезанный
вариант заменён. В задание добавлено требование `nothing is cropped, no door is cut off`.

## Правило для новых комнат

Менять только строку `Room:` и палитру. Остальное дословно — иначе стиль разбежится.
В каждой комнате 2–3 двери-перехода в боковых стенах, центр пола свободен.
Мебель отдельными спрайтами с прозрачным фоном генерировать той же моделью, добавив
`transparent=true` (у gpt-image поддерживается; у mai — проверить).
