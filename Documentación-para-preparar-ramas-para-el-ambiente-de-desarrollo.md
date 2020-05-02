# Preparar ambiente de ERPNEXT

## Para desarrolladores después de instalar todo el ambiente hacer lo siguiente:

## Ubicarse en la carpeta Erpnext
```
cd frappe_docker/frappe-bench/apps/erpnext
```
## Remover el remote actual (upstream)
```
git remote rm upstream
```
## agregar nuevamente el remote (upstream) nuevamente:
```
git remote add upstream https://github.com/Grintsys/GRINTSYS.Leaf.git
```
## Hacer fetch del repositorio
```
git fetch upstream
```
## Verificar que las branch esten todas descargadas
```
git branch
```
## Ubicarse en la branch de desarrollo
```
git checkout Development_Leaf
```
# Preparar ambiente de LEAF

## Ubicarse en la capeta de Leaf Develop
```
cd frappe_docker/frappe-bench/apps/leaf_develop
```
## Remover el remote actual (upstream)
```
git remote rm upstream
```
## agregar nuevamente el remote (upstream) nuevamente
```
git remote add upstream https://github.com/Grintsys/GRINTSYS.Leaf-Develop.git
```
## Hacer fetch del repositorio
```
git fetch upstream
```
## Verificar que las branch esten todas descargadas
```
git branch
```
## Ubicarse en la branch de desarrollo
```
git checkout Develop-Leaf
```
## Para una mejor compilación del proyecto correr:
```
sudo ./dbench migrate
```