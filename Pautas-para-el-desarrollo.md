# UNITY
## Navmesh
### Añadir Nav Mesh Obstacles
Cuando queramos añadir obstáculos que solo afecten a uno de los NavMesh disponibles habrá que tener en cuenta la coordenada Z del Transform de ambos.
<br>Seguiremos los siguiente pasos:
1. Reiniciamos el Transform del NavMesh (si es necesario).
2. Bakeamos el NavMesh.
3. En el caso de utilizar el NavMesh "Spiritual", tras bakear cambiamos la coordenada Z de su Transform a 0.5.
4. Añadimos los Nav Mesh Obstacles y ajustamos la Z de su Transform de la siguiente manera:<br>
    * Si queremos que solo afecte al NavMesh "Spiritual", Z = 0.5.
    * Si queremos que solo afecte al NavMesh "Terrenal", Z = -1.75. 
    * Si queremos que afecte a ambos, Z = 0. 
