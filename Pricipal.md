# Toolkit


## Clases comunes
Actualmente solo contiene la clase Versión extensamente usaba en los restantes paquetes

## Cliente de Base de Datos
Contiene una Interface C++ y varias implementaciones de dicho interfaces con el fin de proveer acceso a base de datos.<br>
Aun esta en desarrollo y se trabaja en un driver para MySQL y PostgreSQL.<br>
Su principal objetivo no es el de servir como driver con extensas funciones sino permitir una conexión abstracta a la base de datos, el problema de acceso a la BD es resulto mediante el proyecto [APIDB](https://github.com/azaeldevel/apidb.git). En este sentido se enfoca en la Flexibiliza de la interfaz y velocidad de acceso.<br>

