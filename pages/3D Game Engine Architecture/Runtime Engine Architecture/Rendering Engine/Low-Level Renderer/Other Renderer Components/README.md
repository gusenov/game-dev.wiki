[Primitive Submission]()

Low-level renderer представляет абстракцию viewport (область видимости) ассоциированную с camera-to-world matrix (матрица связи камеры с миром) и 3D projection parameters (параметры трехмерной проекции) (field of view (поле зрения) и location of the near and far clip planes (расположение ближней и дальней плоскостей отсечения)).

- [Viewports & Visual Screens]()
- [Cameras]()

Low-level renderer также управляет состоянием graphics hardware и game’s shaders через *material system* и *dynamic lighting system*. Каждый submitted primitive (представленный примитив) ассоциирован с материалом и подвергается влиянию `n` dynamic lights (динамических источников света).

- [Materials & Shaders]()
- [Static & Dynamic Lighting]()

- [Texture and Surface Mgmt.]()

- [Text & Fonts]()
- [Debug Drawing (Lines etc.)]()
