Некоторые движки делают это централизованно и консистентно:

- Unreal’s packages
- OGRE’s [ResourceManager](https://github.com/OGRECave/ogre/blob/master/OgreMain/include/OgreResourceManager.h) class

Другие движки используют ad hoc подход оставляя прямой доступ к raw файлам на диске или сжатым архивам:

- Quake’s PAK files