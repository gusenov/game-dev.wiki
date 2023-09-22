```
Resources:

- Animation Resource # 9
   - Formula: object__8__A + object__8__A
- Animation Resource # 7
  - Formula: object__6__A + object__6__A


Prefab # 0:

- Variable: object__0__A
- Animation with Resource # 9
  - Mapping: 8 -> 0


Scene Tree:

- Instance # 1 of Prefab # 0
   - Variable: object__1__A
   - Animation with Resource # 9
      - Mapping: 8 -> 1
- Instance # 2 of Prefab # 0
   - Variable: object__2__A
   - Animation with Resource # 9
      - Mapping: 8 -> 2
- Instance # 3 of Prefab # 0
   - Variable: object__3__A
   - Animation with Resource # 9
      - Mapping: 8 -> 3

- Animation with Resource # 7
   - Mapping: 6 -> 1
- Animation with Resource # 7
   - Mapping: 6 -> 2
- Animation with Resource # 7
   - Mapping: 6 -> 3


Algorithm:

Rename variable A to B in instance # 1 of prefab # 0.
Variables hosts IDs: 1, 2, 3.
For every node, if mapping has host ID as value, then visit resource and pass key.
If formula has key, then rename fragment.




Исходные условия:

Анимация в родительском префабе ссылается на объект в дочернем:

- Instance # 1 of Prefab # 11
   - Animation # 2 has link to variable on host # 4
      - Instance # 3 of Prefab # 33
         - Host # 4 of Variable

Анимация в дочернем префабе ссылается на переменную объекта в родительском:

- Instance # 1 of Prefab # 11
   - Host # 4 of Variable
      - Instance # 3 of Prefab # 33
         - Animation # 2 has link to variable on host # 4

Ход алгоритма для обоих случаев:

Переименовываем переменную у объекта # 4.
Он тут один (без клонов), поэтому список хостов будет: [4].
Обходя дерево в маппинге компонента анимации в объекте # 2 найдем значение 4 по ключу K.
Значит запоминаем ключ K, посещаем ресурс анимации, находим в нем K и меняем имя переменной в формуле.

```
