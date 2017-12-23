Dada la estructura de Angular5, a pesar de en teoria centralizar todo en el servidor backend y agregar una linea como:

```app.use(express.static(path.join(__dirname, '../Angular4/dist')));```


en `server.js`, y de haber creado la version minified et uglified del codigo cliente, aparecen errores al momento de hacer un refresh en un navegador, da la impresion que se genera un conflicto entre el router de Angular5 y el router propio del servidor node.

Incluso si esto hubiese funcionado, estariamos obligados a relanzar el `build` del codigo cliente cada vez que hagamos una modificacion, esto se traduce en un trabajo lento y tedioso.

Despues de una busqueda en internet, lo optimo es arrancar dos servidores, un `ng serve` del lado cliente y un `node server` del lado servidor, pero al hacer esto, Angular5 muestra un error, pues estaria usando `routes` que no le pertenecen (son routes del servidor node).

La solucion es de agregar un pequeno proxy en el directorio root de Angular5 -> `proxy.config.json` donde se establece las redirecciones.

Pero para que nuestro `ng serve` utilice este proxy, hay que agregarle:

```ng serve --proxy-config proxy.config.json```