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
```