# Stateless

Все состояние передается через properties. 
Легко можно распараллеливать.

```cpp
virtual void Visit(TClass1, TProperties) = 0;
virtual void Visit(TClass2, TProperties) = 0;
virtual void Visit(TClass3, TProperties) = 0;
```

# Функтор

На объект visitor-класса можно смотреть как на функцию. 
Можно передать как аргумент в другую функцию.

# Immutability

Конфигурировать при конструировании. 
Конфигурация остается неизменной на всем протяжении жизни объекта.
