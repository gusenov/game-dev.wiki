У каждого элемента должен быть свой адрес, который бы позволял до него добраться.
Должны быть две параллельные иерархии: адресная и предметная.

```cpp
class AddressBase
{    
};

class SceneTreeAddress
    : public AddressBase
{
public:
    ID GetSceneTreeID();
};
    
class SceneTree 
    : public SceneTreeAddress
{
public:
    SceneTreeAddress GetAddress() const;
};
    
class SceneTreeNodeAddress
    : SceneTreeAddress
{
public:
    ID GetSceneTreeNodeID();
};

class SceneTreeNode 
    : public SceneTreeNodeAddress
{
public:
    SceneTreeNodeAddress GetAddress() const;
};
```

Появляется возможность поверхностно работать с элементами.
Например, есть множество файлов каждый из которых содержит какой-то элемент определенного типа.
Нужно их все прочитать и собрать в коллекцию, но не полностью, а только по идентификаторам (адресам).
Можно использовать адресные объекты.

Если нужно обработать какой-то элемент определенного типа, который может храниться в разных местах, 
то в алгоритм обработки можно передать базовый адрес ```AddressBase```,
далее раскрыть его и в зависимости от конкретного адреса достать из нужного места абстрактный элемент для последующей обработки.
