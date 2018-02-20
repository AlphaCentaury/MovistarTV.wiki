# Versión 1.5 “Kruger 60” beta 0 del decodificador IPTViewr para movistar+.
![IPTViewr para Movistar+ 1.5 beta 0](images/v1.5/beta0-main.png)
## Archivos disponibles para descarga

* Instaladores:
  * Español: [IPTViewr_Movistar+_1-5_beta-0_es-es.msi](https://www.alphacentaury.org/data/20180220/IPTViewr_Movistar+_1-5_beta-0_es-es.msi)
  * Inglés: [IPTViewr_Movistar+_1-5_beta-0en-us.msi](https://www.alphacentaury.org/data/20180220/IPTViewr_Movistar+_1-5_beta-0_en-us.msi)
* Documentación:
  * *No disponible*

## Novedades

Esta versión es un **avance de la beta 1**, para poder disfrutar de algunas de las mejoras que introdroducirá la beta 1, como el retorno de la EPG (aunque con funciones básicas).

Se trata de **trabajo en curso**, por lo que las funciones EPG pueden fallar o no funcionar de modo adecuado.

* Recuperación parcial de la funcionalidad EPG
* Se muestra la información del programa en curso y de los dos siguientes (sujeto a la disponibilidad de datos de movistar+)
* Parrilla básica de programa. Se muestran, para todos los canales, el programa en curso y los dos siguientes.
* Grabación de un programa concreto, además de programar cualquier grabación del canal.
* No está disponible la descripción extendida de cada programa ni su imagen preliminar.

![Parrilla de programación](images/v1.5/beta0-epggrid.png)

## Instrucciones de instalación y desinstalación
### Usuarios nuevos
La instalación es realizada utilizando el archivo de Windows Installer proporcionado. La desinstalación puede realizarse de manera directa desde el Panel de Control, seleccionando la opción de desinstalar programas.

### Usuarios ya existentes de la v1.5 alpha previas
l instalador de la *beta *_ es compatible con las instalaciones ya existentes y se instala 'en paralelo'. No es necesario desinstalar previamente la alpha 0, 1, 2, 3, 3b, 3c o 4 y pueden utilizarse ambas versiones.

### Usuarios ya existentes de la v1.0 “Wolf 424”
Esta versión se puede instalar 'en paralelo' y ambas versiones pueden estar simultáneamente instaladas en el equipo, ya que la v1.5 no reemplaza a la v1.0.

## Instrucciones de uso
* En proceso de crear la documentación.

## Problemas y errores conocidos
### Descarga de la información EPG
* La descarga inicial de información tarda unos dos o tres minutos en completarse. Durante ese tiempo, se mostrará una indicación de \"Información de programa no disponible\".
* La descarga de la información de la guía se realiza en segundo plano, de manera invisible
* Al no mostrarse información del estado y progreso de descarga, cualquier error ocurrido (fallo de conexión, información no válida, etc) pasará desapercibido.
* En general, si se observa que la información EPG está anticuada, basta con cerrar y abrir de nuevo el programa.
### Fallos menores
* **Guía de programas**
  * Los botones de adelante/atrás de la parte inferior (miniguía) no cambian la selección en la rejilla.
  * Si se selecciona un programa sin información, la miniguía puede mostrar la información de otro canal.
* **Lista de canales**
  * La miniguía se actualiza automáticamente cada 60 segundos y vuelve siempre al programa en curso.
  * En el modo de visualización por defecto, debajo del nombre del canal no aparece información adicional del mismo (normalmente el tipo de canal)
* Algunos textos se muestran en inglés
* Algunos canales no tienen logotipo o no es el correcto