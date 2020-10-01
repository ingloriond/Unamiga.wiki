Tutorial por Alejandro González @ingloriond

Hay varias formas de programar el STM32 con un conversor  USB-TTL, yo voy a explicar una de ellas(versión GUI). Para tal efecto, lógicamente, no hará falta un USB-TTL, un STM32 y el Programa STM32 Flash loader Demo. https://www.st.com/en/development-tools/flasher-stm32.html#get-software.

Debemos conectar los pines de comunicación del conversor USB-TTL (TX y RX) a los pines de UART1 del STM32, que son el A10 y A9 tal que así

![esquema](https://user-images.githubusercontent.com/31018768/94743418-a4742a00-0377-11eb-8361-be0e73b2de7f.jpg)
![pequeño](https://user-images.githubusercontent.com/31018768/94743605-f1580080-0377-11eb-972f-9bf51fc05f83.jpg)

Ahora debemos mover el jumper Boot0 para poner el stm32 en modo programación(HIGH)

![programar-stm32-arduino-jumpers](https://user-images.githubusercontent.com/31018768/94743730-2d8b6100-0378-11eb-95a5-af0847d47ea7.jpg)

Arrancamos el STM32 Flash Loader  y comprobamos que el puerto COM autodetectado corresponde con el nuestro.

![1](https://user-images.githubusercontent.com/31018768/94744396-30d31c80-0379-11eb-989d-72437222efbc.png)

le damos a siguiente y si lo ha detectado saldrá asi

![2](https://user-images.githubusercontent.com/31018768/94744497-5d873400-0379-11eb-87e7-edeb71ffdc6c.png)

seleccionamos el target y le damos a siguiente

![3](https://user-images.githubusercontent.com/31018768/94744618-9a532b00-0379-11eb-9b57-7cd43e6b0974.png)

seleccionamos Download to Device y cargamos nuestro bin

![4](https://user-images.githubusercontent.com/31018768/94744696-b35bdc00-0379-11eb-8944-19b323a060ab.png)

damos a siguiente y comienza el flasheo

![5](https://user-images.githubusercontent.com/31018768/94744772-d5555e80-0379-11eb-8604-3d34620e45bb.png)

si todo ha salido bien habremos tenido éxito y nos saldrá todo ok

![6](https://user-images.githubusercontent.com/31018768/94744818-e7370180-0379-11eb-9cb3-361578a7a9d7.png)

### Importante!! Después de la programación, antes de apagarlo habrá que volver el jumper a la izquierda(LOW)

Suerte!!!!





