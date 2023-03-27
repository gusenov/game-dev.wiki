# Human Interface Devices (HID)

**Player input/output system** или **human interface device (HID) layer**

Каждой игре необходимо обрабатывать ввод получаемый с различных human interface devices (HIDs).

[Physical Device I/O]()

Называют **player I/O component** потому что игроку может предоставляться output через HID:

- force feedback/ rumble on a joypad (принудительную обратную связь/вибрацию на джойстике)
- audio produced by the Wiimote

Архитектура у HID engine component такая чтобы развести low-level details of the game controller(s) on a particular hardware platform и high-level game controls (элементов управления высокого уровня). Он перенаправляет raw data приходящие от hardware вводя

- dead zone around the center point of each joypad stick, (мертвую зону вокруг центральной точки каждого джойстика)
- debouncing button-press inputs, (разделяет нажатия кнопок)
- detecting button-down and button-up events, (обнаруживает события нажатия кнопок и их отключения)
- interpreting and smoothing accelerometer inputs (e.g., from the PlayStation
Dualshock controller) (интерпретирует и сглаживает входные данные акселерометра (например, от контроллера PlayStation Dualshock))

[Mechanism allowing the player to customize the mapping between physical controls and logical game functions]()

Включает систему для обнаружения:

- chords (multiple buttons pressed together), (синхронного нажатия нескольких кнопок одновременно)
- sequences (buttons pressed in sequence within a certain time limit) (комбинаций нажатий (кнопки нажимаются последовательно в течение определенного периода времени))
- and gestures (sequences of inputs from the buttons, sticks, accelerometers, etc.) (жестов (последовательности входных сигналов от кнопок, джойстиков, акселерометров и т. д.))

[Game-Specific Interface]()