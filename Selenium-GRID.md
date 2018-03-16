Documentación sobre GRID: https://www.seleniumhq.org/docs/07_selenium_grid.jsp

Cómo lanzar un Hub (Server) y un nodo?

`java -jar selenium-server-standalone-<version>.jar -role hub`
`java -jar selenium-server-standalone-<version>.jar -role node`

Nota: Si tengo varios nodos en otras maquinas hay que especificarle dónde está el hub. Esto se puede hacer de la siguiente forma:
`java -jar selenium-server-standalone-<version>.jar -role node  -hub http://<ip_del_hub>:4444/grid/register`

En el ejemplo anterior, donde el hub y el nodo están en la misma máquina, el siguiente comando también es válido
`java -jar selenium-server-standalone-<version>.jar -role node  -hub http://127.0.0.1:4444/grid/register`

De dónde me bajo el jar?
https://goo.gl/UzaKCo

Si no funciona, van a https://www.seleniumhq.org/download/ y bajan el Selenium Standalone Server que ahora está en la versión 3.11

Arquitectura de GRID -> http://www.seleniumframework.com/wp-content/uploads/2015/01/Overall_GRID_architecture.png
