# Diagram

```
LEGEND:

N   : Static Node
D   : Dynamic Node
o-o : Mapping
```

![](Example.png)

# Desciption

```
LEGEND:

- : Persistent
* : Transient
PROTO : Prototype

PREFABS:


- N8
   - N10


- N2
   - D8      { PREFAB: N8, MAP: {N8:D8, N10:N100}, PROTO:N8  }
      * N100 {                                     PROTO:N10 }
   - N6


- N3
   - N5


- N4
   - D2          { PREFAB: N2, MAP: {N2:D2, D8:D88, N100:N1000, N6:N66}, PROTO:N2  }
      * D88      { PREFAB: N8, MAP: {       N8:D88,  N10:N1000        }, PROTO:D8  }
         * N1000 {                                                       PROTO:N10 }
      * N66      {                                                       PROTO:N6  }
   - D3          { PREFAB: N3, MAP: {N3:D3, N5:N55                    }, PROTO:N3  }
      * N55      {                                                       PROTO:N5  }


- N1


SCENE:

- Nroot
   - D1              { PREFAB: N1, MAP: {N1:D1}, PROTO:N1 }
   - D4              { PREFAB: N4, MAP: {N4:D4, D2:D22, D88:D888, N1000:N10000, N66:N666, D3:D33, N55:N555}, PROTO:N4 }
      * D22          { PREFAB: N2, MAP: {       N2:D22,  D8:D888,  N100:N10000,  N6:N666                  }, PROTO:D2 }
         * D888      { PREFAB: N8, MAP: {                N8:D888,   N10:N10000                            }, PROTO:D8 }
            * N10000 {                                                                                       PROTO:N10}
         * N666      {                                                                                       PROTO:N6 }
      * D33          { PREFAB: N3, MAP: {                                                 N3:D33,  N5:N555}, PROTO:D3 }
         * N555      {                                                                                       PROTO:N5 }
```

Assertions:

- Mapping инстанса всегда содержит ключи из префаба
- Prototype всегда persistent, это позволяет найти исходник в префабе

# Problem

```
Selected object for edit: N555
Selected object as  link: N10000
```

Редактирует объект ```N555```.
Внутри него создается ссылка на объект ```N10000```.

# Solution

Поиск общего префаба:

```
Common dynamic node: D4
Selected object for edit:
N555, D33, D4
Selected object as link:
N10000, D888, D22, D4

Common prefab: N4
```

Поиск оригинального исходника редактируемого объекта:

```
Prefab for edit: N3
Node for edit: 
N555.prototype.ID == N5.ID
```

Поиск идентификатора для вставки в ссылку.

```
Link:

N10000 in D888  <>  N10 in N8
D888   in D22   <>  D8  in N2    
D22    in D4    <>  D2  in N4    


N10             in                      N8
N10   -> N100   in              N2     .N8[D8]
N100  -> N1000  in       N4    .N2[D2] .N8[D88]
N1000 -> N10000 in Nroot.N4[D4].N2[D22].N8[D888]
```

Искомое значение: ```N1000```.
Выбранный объект ```N10000``` представлен как ```N1000``` в общем префабе ```N4```.

# Algorithm

```
ID FindInsertionId(ID aEditedNodeId, ID aPickedNodeId)
{
    editedNode = GetNode(aEditedNodeId)
    pickedNode = GetNode(aPickedNodeId)

    // По умолчанию результатом является то что выбрано со сцены
    ID resultId = pickedNode.ID

    lowestCommonDynamicAncestor = editedNode.FindLowestCommonDynamicAncestorWithSelf(pickedNode)

    // Если редактируемый объект и выбранный объект не накрыты одним инстансом,
    // то вернуть выбранный ID как есть
    if (!lowestCommonDynamicAncestor)
        return resultId

    // Если редактируемый объект и выбранный объект находятся в одном инстансе,
    // то результатом будет ID прототипа выбранного объекта
    resultId = pickedNode.prototypeID
    
    // Если выбранный объект находится не просто в одном инстансе с редактируемым,
    // а еще вложен в какой-то или какие-то другие инстансы,
    // то нужно пройти по иерархии родителей снизу вверх,
    // в каждом старшем предке находить предыдущего младшего предка…

    ancestors = pickedNode.GetDynamicAncestors()
    for (int i = 1; i < ancestors.size(); ++i)
    {
        // Текущий старший предок
        ancestor = ancestors[i]
        prefabId = ancestor.prefabID
        prefab = GetPrefab(prefabId)

        // Прерыдущий младший предок в текущем старшем предке
        previousAncestor = ancestors[i - 1]
        prototypeId = previousAncestor.prototypeID
        prototype = prefab.FindChildRecursive(prototypeId)
        
        // Получаем ID выбранного объекта в текущем старшем предке,
        // для этого у предыдущего младшего предка размещенного в текущем старшем предке,
        // смотрим маппинг в котором указан ID который будет использоваться 
        // для выбранного объекта в текущем старшем предке
        resultId = prototype.mapping.MapFrom(resultId)  // GetInstanceId

        // Если дошли до общего предка, который накрывает и редактируемый объект и выбранный, то выход 
        if (ancestor == lowestCommonDynamicAncestor)
            break
    }

    return resultId
}
```

Алгоритм предполагает что если в сцене есть инстанс ```A``` и в него вложен инстанс ```B```,
то у инстанса ```B``` идентификатор прототипа указывает на инстанс ```B``` в префабе ```A```,
а не на корень префаба ```B```.
Если у инстанса идентификатор прототипа всегда указывает на корень его префаба,
то идентификатор вложенного инстанса в префабе надо получать по другому.
Нужно взять маппинг обволакивающего инстанса,
далее идти по обволакивающему префабу,
и брать в маппинге key-value для очередного узла из префаба,
если value будет равно идентификатору узла прототип которого ищем в префабе,
то считаем что мы нашли прототип в префабе.

