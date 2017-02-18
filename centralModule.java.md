# Ce qui se trouve dans centralModule.java

centralModule est la partie du code qui fait le traitement d'image. Les fonctions sont séparer en trois section: *Les __getters__, les __setters__ et les __autres__*.

***
## Les *setters*

Dans la catégorie des *setters*, il y a:

### `changeTargetMode (int target)`
`changeTargetMode` va simplement changer le mode de cible que la vision va chercher. **0 = default/debug**
### `setHSV (short minH,short minS,short minV,short maxH,short maxS,short maxV)`