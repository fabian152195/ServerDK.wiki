

![diagramaClases](https://github.com/fabian152195/ServerDK/blob/master/diagramaClases.png)

## Descripción

A continuación se muestra el diagrama de clases para este proyecto. Las clases Crocodile, y Fruit, poseen una relación no estrictamente dependiente con la clase Game. Es decir, Game puede existir sin la presencia de Crocodile y Fruit, pero estos no pueden existir sin Game. DKJr posee una relación estrictamente dependiente con Game, pues ni uno ni el otro pueden 'existir' o funcionar sin el otro.

Por otra parte, para facilitar los 'observadores' y multijugadores (o bien jugadores en distintas salas) se creo el JSONManager, que tiene una relación estrictamente dependiente con Game, pues uno de ambos sin el otro no es funcional.