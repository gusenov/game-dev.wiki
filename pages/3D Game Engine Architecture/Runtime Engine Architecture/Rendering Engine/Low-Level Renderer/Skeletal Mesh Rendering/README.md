Также имеет отношение к [Skeletal Animation]().

Skeletal mesh rendering component это мост (bridges) для преодоления разрыва (gap) между renderer и animation system. Тут наблюдается tight cooperation, но интерфейс well defined. 

- Animation system продуцирует позу для каждой кости в скелете (skeleton),
- и эти позы передаются в rendering engine как palette of matrices.
- Renderer трансформирует (transforms) каждую вершину матрицей или матрицами в палитре чтобы сгенерировать final blended vertex position. Этот процесс называется skinning.