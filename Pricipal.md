# Toolkit


## Clases comunes
Actualmente solo contiene la clase Version extensamente usaba en los restantes paquetes

## Cliente de Base de Datos
Contiene una Interface C++ y varias implemeteaciones de dicho interface con el fin de proveer acceso a base de datos.<br>
Aun esta en desarrollo se trabaj en un driver para MySQL y PostgreSQL.<br>
Su principal objetivo no es el de servir como driver con extencas fuciones sino permitir un conector abtracta a la BD, el problema de acces a la BD es resulto mediante el proyecto [APIDB](https://github.com/azaeldevel/apidb.git). En este sentio se enfoca en la Flexibilad de la interfac y velocidad de acceso.<br>

