## Convirtiendo .sof a .jic en Intel Quartus Prime
por Alejandro González @ingloriond

1 En el menú Archivo, seleccione Convert Programming Files.

![1](https://user-images.githubusercontent.com/31018768/93766783-3e6d0180-fc17-11ea-9b44-ddb3adc68c1a.png)

2 En el cuadro de diálogo Programming Files Type, seleccione JTAG Indirect Configuration File (.jic).

![2](https://user-images.githubusercontent.com/31018768/93766811-4f1d7780-fc17-11ea-83fd-52c439db2063.png)

3 En el campo Configuration Device, especifique el dispositivo de configuración serial (EPCQ64).

![3](https://user-images.githubusercontent.com/31018768/93766838-5a70a300-fc17-11ea-8e95-8eedd3cad723.png)

4. En el campo Nombre de archivo, busque el directorio de destino y especifique un nombre de archivo de salida.

![4](https://user-images.githubusercontent.com/31018768/93766881-6b211900-fc17-11ea-9417-1c9072b46c1d.png)

5. Resalte SOF Data en la ventana Archivos de entrada para convertir. Haga clic en Agregar archivo

![5](https://user-images.githubusercontent.com/31018768/93766908-7bd18f00-fc17-11ea-953b-faa50cdaf47f.png)

6. Seleccione el archivo .sof que desea convertir en un archivo .jic. haga clic en Aceptar

7. Resalte Flash Loader y haga clic en Agregar dispositivo.

![6](https://user-images.githubusercontent.com/31018768/93766956-8d1a9b80-fc17-11ea-9fee-07497a58b382.png)


8. En el cuadro de diálogo Seleccionar dispositivos, seleccione el FPGA seleccionado que está utilizando para programar el dispositivo de configuración en serie y haga click en Ok

![7](https://user-images.githubusercontent.com/31018768/93767010-9efc3e80-fc17-11ea-96c2-8507eccc59db.png)

9. Haga clic en Generar.

![8](https://user-images.githubusercontent.com/31018768/93767018-a1f72f00-fc17-11ea-999a-cde2f9318eff.png)































Nota: la casilla de verificación Archivo de mapa de memoria está marcada de forma predeterminada. El programador Intel® Quartus® Prime genera el archivo de asignación de asignación de memoria junto con el archivo .jic. Puede desactivar esta opción desactivando la casilla de verificación.

@ingloriond 1/07/2019