Графические SDK требуют какого-то кода для 

- перечисления доступных графических устройств
- их инициализации
- настройки render surfaces
    - back-buffer
    - stencil buffer
    - etc.

Это все делает компонент graphics device interface (интерфейс графического устройства).

В PC game engine рендерер интегрируется в Windows message loop. Пишется “message pump” (конвейер сообщений), который обслуживает ожидающие (pending) Windows messages, а в другое время запускает render loop снова и снова как можно быстрее. Это связывает (ties) game’s keyboard polling loop и renderer’s screen update loop. Такое соединение (coupling) нежелательно, но зависимость можно минимизировать.

[Graphics SDKs]()