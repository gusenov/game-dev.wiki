Game objects должны коммуницировать друг с другом.

Например объект посылающий message может просто вызвать member function у receiver object.

Event-driven architecture (как в типичном graphical user interface) является общим подходом для inter-object communication (взаимодействие объектов).

В event-driven system, sender создает маленькую data structure под названием `event` или `message`, содержащую message’s type и любые посылаемые argument data.

Event передается к receiver object путем вызова его event handler function.

События также могут храниться в queue для обработки в будущем.