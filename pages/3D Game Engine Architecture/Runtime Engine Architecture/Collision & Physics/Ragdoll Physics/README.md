Также имеет отношение к [Skeletal Animation]().

Rag doll (Тряпичная кукла) это limp (часто dead) animated character (мягкий (часто мертвый) анимационный
персонаж), чье движение тела (bodily motion) симулируется системой физики (simulated by the physics system). Physics system определяет позиции и ориентации различных частей тела, рассматривая их как связанную систему твердых тел (constrained system of rigid bodies).

Есть tight coupling (тесная связь) между animation и physics systems при использовании rag dolls (тряпичных кукол). Animation system вычисляет palette of matrices требующуюся в rendering engine для того чтобы отрисовать персонажа на экране.