Libreria BluePad para la configuración de los controles y mapeo de sus botones, se utilizó esta librería ya que tenía configurada esta página.

Se puede configurar el microcontrolador, después de cargar y hacer las particiones del Esp32 ([Paso 1](https://github.com/oscar00v/Tesis00v/wiki/Flashing-firmware-Windows-10)), se puedo conectar a una Web Bluethood:
[Blue Retro Web Bluthood page](https://blueretro.io/blueretro.html)

Sin tener conectado ningun dispositivo se puede abrir la página del Bluereto:
![Screenshot 2022-11-10 162923](https://user-images.githubusercontent.com/81721335/201219671-7462c17b-df22-4032-bcd0-658437a77452.jpg)

Conectar el microcontrolador con la pagina. Se nesecita habilitar el Bluethood de la computadora para establecer la conexión
![BlueRetro Advance config - Google Chrome 11_10_2022 4_32_38 PM](https://user-images.githubusercontent.com/81721335/201220131-0511109d-65f7-4f91-8b09-631348e5dd7e.png)

En ocasiones no se conecta correctamente, en este caso se recomienda desconectar el Esp32 de la energía y volverlo a conectar.

Una vez conectado se verá la página de la siguiente manera:
![Screenshot 2022-11-10 164147](https://user-images.githubusercontent.com/81721335/201221367-a105004d-8f11-465f-aca3-2ec393b1524f.jpg)

Se puede cambiar la configuración de los siguentes parámetros:

**System**: GC(GameCube) "En este apartado se tiene que ver el sistema que se cargó al Esp32".

**Modo**: GamePad (Para configurar un control) "Se selecciona este para poder aparear un control inalámbrico, también se puede poner un teclado, mouse o alguna otra alternativa".

**Src lable**: XBOX ONE S / X|S (Se selecciona la familia del control que se va a utilizar) "Se puede seleccionar cualquier otra familia".

**Dst Lable**: GameCube (Se puede dejar como Default)  "Por la configuración en la que se encuentra ya esta configurado esta opción según la consola que se cargó se cargo el Esp32, se puede seleccionar la misma consola a utilizar para disminuir errores".

![Screenshot 2022-11-10 1641472](https://user-images.githubusercontent.com/81721335/201222793-9e524943-fec2-47ea-836f-91927012d329.jpg)
