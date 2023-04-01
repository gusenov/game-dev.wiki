# Visual Effects

Визуальные эффекты

Effects system component управляет рендерингом частиц (particles), надписей (decals) и других визуальных эффектов по отдельности.  

Particle и decal systems являются различными компонентами rendering engine и действуют как input для low-level renderer.

- [Particle & Decal Systems]()

Light mapping, environment mapping и shadows обрабатываются внутри rendering engine.

- [Light Mapping & Dynamic Shadows]()
- [Environment Mapping]()

Full-screen post effects могут быть реализованы как встроенная часть рендерера или как отдельный компонент, который работает с выходными буферами (output buffers) рендерера.

- [Post Effects]()

- [HDR Lighting]()
- [PRT Lighting, Subsurf, Scatter]()