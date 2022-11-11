# Familia PS
## Dualshock 3 & Dualshock 4
Para esta version se nesecita utliziar el software: [Sixaxis pair tool](https://sixaxispairtool.en.lo4d.com/windows#:~:text=The%20Sixaxis%20Pair%20Tool%20is,games%20with%20your%20PS3%20controller.)

Se nesecita encontrar la MAC address del dispositivo a apariar

![Screenshot 2022-11-10 172239](https://user-images.githubusercontent.com/81721335/201226675-e0145abe-cef5-4fe9-9fd5-450fe45ea0aa.jpg)

Para encontrar la MAC address del Esp32 se puede hacer uso de cualquier terminal serial como : [TeraTerm](https://ttssh2.osdn.jp/index.html.en)
 o [Putty](https://www.putty.org/)

Escoger el puerto el cual se establece la comunicacio del Esp32:

![teraterm](https://user-images.githubusercontent.com/81721335/201227111-7333b415-2149-4b4f-9af5-5ae5914e0b94.jpg)

Terminal SetUP:

![Screenshot 2022-11-10 172859](https://user-images.githubusercontent.com/81721335/201227401-4583d883-746c-47ef-88e9-0bf531058c7e.jpg)

Buscar la MAC address: 
![Screenshot 2022-11-10 174651](https://user-images.githubusercontent.com/81721335/201229551-6d258d03-ce35-4ef1-a314-a9b7e3114cd0.jpg)

Actualizar la MAC address del control con el programa de Sixaxis pair Tool, con esto el controlo y el Esp ya deberian de aparearse sin problemas

***

# Familia Xbox
## Xbox One S/ X|S
La configuracion para este es muy sencilla, una vez conectandolo o energizando el Esp32 se pone en modo apareamiento, el controla a su vez se nesecita poner en modo de apariamiento y esperar a que se comuniquen entre ambos, si no se comuinican se nesecitan apagar los 2 dispositivos y volver a vincularlos, se recomienda hacer uso de la configuracion en [Blue Retro Web Bluthood page](https://github.com/oscar00v/Tesis00v/wiki/Configuracion-del-control)

***

# Familia de Nintendo 
Para estos controles la configuracion es la misma que la del Xbox, tambien se recomienda hacer uso de [Blue Retro Web Bluthood page](https://github.com/oscar00v/Tesis00v/wiki/Configuracion-del-control) en el caso de no poderse conectar como ultimo recurso