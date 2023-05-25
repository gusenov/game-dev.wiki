
```

Resources:

- Animation Resource 3
   - Binding 8

- Timeline Resource 4
   - Animation Resource 3  // reference

- Animation Resource 28
   - Binding 27

- Timeline Resource 26
   - Animation Resource 28  // reference

- Prefab Resource 5
   - Animated Node 6
   - Timeline Node 7
      - Timeline Component -> Timeline Resource 4
         - Mapping
            - 8 -> 6
   - Animated Node 24
   - Timeline Node 25
      - Timeline Component -> Timeline Resource 26
         - Mapping
            - 27 -> 24




- Animation Resource 15
   - Binding 16

- Timeline Resource 17
   - Animation Resource 15  // reference

- Prefab Resource 18
   - Animated Node 19
   - Timeline Node 20
      - Timeline Component -> Timeline Resource 17
         - Mapping
            - 16 -> 19




- Animation Resource 1
   - Binding 12

- Timeline Resource 2
   - Animation Resource 1  // reference




- Scene Resource 9

   - Animated Node 10
   - Timeline Node 11
      - Timeline Component -> Timeline Resource 2
         - Mapping
            - 12 -> 10

   - Prefab Resource 5 Instance 13
      - Animated Node 14
      - Timeline Node 17
         - Timeline Component -> Timeline Resource 4
            - Mapping
               - 8 -> 14
      - Animated Node 29
      - Timeline Node 30
         - Timeline Component -> Timeline Resource 26
            - Mapping
               - 27 -> 29

   - Prefab Resource 18 Instance 21
      - Animated Node 22
      - Timeline Node 23
         - Timeline Component -> Timeline Resource 17
            - Mapping
               - 16 -> 22
```




# Пример 1

Копирование из таймлайна 17 анимации 3 в таймлайн 23.

Что нужно скопировать:

1) Ресурс анимации 3

```
- Animation Resource 3
   - Binding 8
```

2) Маппинг с компонента таймлайна 17 в сцене чтобы знать на что указывает binding 8:

```
- Mapping
   - 8 -> 14
```

Если скопировать маппинг с оригинального таймлайна 7:

```
- Mapping
   - 8 -> 6
```

то при вставке в другой префаб 18, там не будет найден ID 6.




# Пример 2

Копирование из таймлайна 17 анимации 3 в таймлайн 30.

Что нужно скопировать:

1) Ресурс анимации 3

```
- Animation Resource 3
   - Binding 8
```

2) Маппинг с компонента таймлайна 17 в сцене чтобы знать на что указывает binding 8:

```
- Mapping
   - 8 -> 14
```

Если скопировать маппинг с оригинального таймлайна 7:

```
- Mapping
   - 8 -> 6
```

то т.к. вставка делается в тот же самый префаб 5, там будет найден ID 6.

Но если всегда копировать маппинг с оригинального таймлайна, то ломается пример 1.
Поэтому здесь надо будет глобальный ID 14 заменить на 6 через ```FindInsertionId```.
