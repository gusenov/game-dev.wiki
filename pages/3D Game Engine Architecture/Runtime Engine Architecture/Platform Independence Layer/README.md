Уровень независимости от платформы

Чем больше платформ, тем больше рынок.

Это слой сидит поверх hardware, drivers, operating system и другого third-party software и ограждает остальную часть движка от знания нижележащей платформы оборачивая (wrapping) определенные функции интерфейса в кастомные функции, которые находятся под контролем разработчика на каждой целевой платформе.

Причины делать “wrap” функций на слое платформенной независимости:

- Некоторые application programming interfaces (APIs) или функции в старых "стандартных" библиотеках таких как C standard library могут значительно различаться от платформы к платформе.
- Даже при использовании полностью кроссплатформенных библиотек таких как Havok нужна изоляция от будущих изменений, таких как переход движка на другую collision/physics библиотеку.

[Platform Detection]()

[Primitive Data Types]()

[Collections and Iterators]()

[File System]()

[Networking]()

[Hi-Res Timer]()

[Threading Library]()

[Graphics Wrappers]()

[Physics/Coll. Wrapper](