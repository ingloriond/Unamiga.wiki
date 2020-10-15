## Como grabar cores en el UnAmiga (EP4CE22)

por jepalza

Fuente original: [[http://forofpga.es/viewtopic.php?f=140&t=8]]

Debes de tener un grabador USB-Blaster e instalar el programador del Quartus. El programador, se puede usar el módulo independiente, no es necesario instalar el Quartus 12.1 completo. La versión "standalone" la podéis encontrar aquí [[https://www.filehosting.org/file/details/900081/QuartusProgrammerSetup-12.1_177-windows.exe]]. Muchos usuarios reportan que al instalar el Quartus no les crea los accesos directos en el escritorio. La ubicación standard es la siguiente C:\altera\12.1\qprogrammer\bin\quartus_pgmw.exe

## Importante, además del USB-Blaster debes tener alimentada la FPGA, si no dará error

Ahora, para grabar, tenemos dos posibilidades, bien en modo "volátil" o "permanente". EL volátil, lo mete en la RAM de la FPGA, y al apagar se pierde. Es muy rápido de grabar, solo 5 segundos, y es ideal si vas a estar cambiando de cores (por ejemplo, el otro core que tengo preparado, el del Next186)
Pero entiendo que querréis el permanente, que lo graba en la flash especial "EPCQ64". Este proceso tarda unos 30 segundos.

Para el modo temporal, se usan los ficheros de extensión ".SOF" y para el fijo los de tipo ".JIC"

Como vale mas una imagen que mil palabras, dejo fotos del proceso.

Modo volátil (SOF)

![Sin título](https://user-images.githubusercontent.com/31018768/93724227-75a2ca80-fba5-11ea-8bc7-4d164dc32757.jpg)

Modo permanente (JIC)

![Sin título2](https://user-images.githubusercontent.com/31018768/93724265-cb777280-fba5-11ea-852a-88cf42ae0c23.jpg)

Nota: Si ademas, somos "programadores", y hacemos nuestros propios cambios al core, para volver a generar el fichero ".JIC" de la flash permamente, os dejo "el cómo", sacado de la documentación oficial, adaptado a nuestra flash.

![Sin título3](https://user-images.githubusercontent.com/31018768/93724296-18f3df80-fba6-11ea-980b-e6a54a2cfd38.jpg)

