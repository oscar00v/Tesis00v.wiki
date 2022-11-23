1) Descargar el firmware del Esp32. [Flash Download Tools](https://www.espressif.com/en/support/download/other-tools)

2) Unzip en un folder.

3) Ejecutar  flash_download_tool_x.y.z.exe

![flash_tool](https://user-images.githubusercontent.com/81721335/197898086-2ed8f995-edd5-42f4-9927-c4bff258b6b8.png)

4) Seleccionar Develop mode en despues de seleccionar el chip a utilizar Esp32.

![flash_mode](https://user-images.githubusercontent.com/81721335/197898234-da32c48c-092c-444d-93a2-cbec3ecd27ee.png)

5) Seleccionar los siguientes campos para botear el Esp32 (establecer estos parámetros en el espacio de memoria).

* 0x1000 bootloader.bin
* 0x8000 partition-table.bin
* 0x10000 (Prefered Consol).bin

Los archivos los puedes encontrar en esta liga: https://drive.google.com/file/d/1396vT5BOdnFY7QuMxmFZ91IA8xeiRvLQ/view?usp=sharing

![campos frimware](https://user-images.githubusercontent.com/81721335/197903184-f972491f-6081-44f7-8d32-afe64feee6f1.jpg)

6) Seleccionar el COM adecuado.

7) Precionar Start.

8) En algunos Esp32 se necesita presionar el botón de boot (Eneable) físico encontrado en la tarjeta PCB.

9) Esperar a que termine.
