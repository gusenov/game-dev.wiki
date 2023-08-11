#

##

На вход поступает последняя версия строки,
а также триплет ```{position, charsRemoved, charsAdded}```.

Триплет передается в функцию ```ts_tree_edit```.
После этого вызова затронутые узлы в syntax tree должны обнаруживаться через ```ts_node_has_changes```.

##

Этап ```UpdatePositionByParseTreeNodeId```.
Обходим syntax tree, интересуют только узлы для которых ```ts_node_type``` возвращает ```SymbolGroupName::kObjectName```.
В ```SymbolGroupMap``` ищем mapping по ID узла в syntax tree.
Если ```ts_node_has_changes``` для узла из syntax tree дает ```true```, то удаляем из ```SymbolGroupMap``` этот mapping по позиции. Т.е. если mapping тронули, то удаляем его.
Иначе в найденном маппинге обновляем позицию исходя из данных в узле из syntax tree.

##

```ts_parser_parse_string```

##

Обходим syntax tree, интересуют только узлы для которых ```ts_node_type``` возвращает ```SymbolGroupName::kObjectName```.

Этап ```UpdateParseTreeNodeIdByPosition```.
Берем из узла из syntax tree ```start``` и ```stop```.
Ищем в ```SymbolGroupMap``` mapping по этой позиции.
Если находим то прописываем/обновляем ему ID от узла из syntax tree.

Этап ```AddNewMappingByPosition```.
Берем из узла из syntax tree ```start``` и ```stop```.
В ```SymbolGroupMap``` не должно быть маппинга с такой позицией.
Добавляем в ```SymbolGroupMap``` новый mapping взяв из узла из syntax tree: start, stop, ID.

##

```DeleteMappingByPosition```.
Проходим по всем маппингам в ```SymbolGroupMap```.
Берем позицию из маппинга и ищем в syntax tree узел с такой позицией.
Если не находим, то удаляем этот mapping из ```SymbolGroupMap```.
