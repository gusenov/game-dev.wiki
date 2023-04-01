# Scene Graph  ∕  Culling Optimizations

Граф сцены/оптимизация наложений

Low-level renderer рисует представленную (submitted) геометрию не уделяя внимание тому видима ли эта геометрия в действительно (кроме отбраковки и обрезки задней поверхности в усеченной камере (back-face culling and clipping triangles to the camera frustum)). Нужен higher-level component для того чтобы ограничить количество представленных примитивов (primitives submitted) для рендеринга базируясь на некоторой форме определения видимости.

Для маленьких игровых миров достаточно простого frustum cull (обрезка по пирамиде видимости) (т.е. удаление объектов, которые камера не “видит”). Для больших игровых миров нужна advanced spatial subdivision data structure (продвинутая структуру данных пространственного разбиения) чтобы увеличить эффективность рендеринга позволяя быстро определить potentially visible set (потенциально видимый набор) (PVS) объектов. Spatial subdivisions (Пространственные разбиения) могут принимать много форм

- binary space partitioning tree (двоичное дерево разбиения пространства)
- quadtree (дерево квадрантов)
- octree (дерево октанов)
- *k*d-tree (дерево kd)
- sphere hierarchy (иерархия сфер)

Spatial subdivision иногда называется scene graph, хотя технически последний представляет собой особый вид структуры данных и не является пространственным разбиением. Методы portals или occlusion culling (обнаружение наложений) также могут применяться в этом слое рендеринга.

Low-level renderer полностью независим (agnostic) к типу используемого spatial subdivision или scene graph. Это позволяет различным игровым командам переиспользовать код primitive submission, но скрафтить PVS determination system специфичную под потребности каждой команды. Дизайн [OGRE open source rendering engine](https://www.ogre3d.org/) хороший пример этого принципа в действии. OGRE предоставляет plug-and-play scene graph архитектуру. Разработчики игр могут выбирать из уже реализованных графов сцены или предоставить свою кастомную имплементацию.

- [Spatial Hash (BSP Tree, kd-Tree, ...)]()
- [Occlusion & PVS]()
- [LOD System]()
