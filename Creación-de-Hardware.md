# Tabla de contenido
* [SNES](https://github.com/oscar00v/Tesis00v/wiki/Creaci%C3%B3n-de-Hardware#adaptacion-snes)
* [N64](https://github.com/oscar00v/Tesis00v/wiki/Creaci%C3%B3n-de-Hardware#nintendo-64)
* [GameCube](https://github.com/oscar00v/Tesis00v/wiki/Creaci%C3%B3n-de-Hardware#gamecube)

***
## Adaptacion Snes
Pinout

![SNES pin out](https://user-images.githubusercontent.com/81721335/199123764-0bb2522d-9654-4143-81d3-2cebac910458.png)


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Oscar/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Oscar/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">

* Conexiones acorde a la tabla segun los Pines:

GPIO | Cord | Pin | Name | USE
-- | -- | -- | -- | --
VIN | SNES p1 | 1 | 5v | Power
GPIO 5 | SNES p1 | 2 | P1_CLK | Player1 Clock
GPIO 32 | SNES p1 | 3 | Latch | Latch
GPIO 19 | SNES p1 | 4 | Pi_D0 | Data 1
GPIO 21 | SNES p1 | 5 | P1_D1 | Data 2
GPIO 23 | SNES p1 | 6 | P1_Sel | Control Select
GND | SNES p1 | 7 | Gnd | Power



</body>

</html>

![diagrama fisico esp32](https://user-images.githubusercontent.com/81721335/199125405-5d61d835-9b8e-40d0-8aaa-46f22acbc87d.jpg)

***

## Nintendo 64
Pinout

![n64 diagrama pin](https://user-images.githubusercontent.com/81721335/199129130-0f54be29-ed9c-4abb-842e-ab6e4ae7998e.png)

* Conexiones acorde a la tabla segun los Pines:


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Oscar/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Oscar/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



GPIO | Cord | Pin | Name | USE
-- | -- | -- | -- | --
VIN | N64 P1 | 1 | 3.3V | Power
GPIO 19 | N64 P1 | 2 | P1_D | P1 Data
GND | N64 P1 | 3 | GND | Power



</body>

</html>

![Conexion N64(1)](https://user-images.githubusercontent.com/81721335/199129571-2307dbea-0937-4a20-8de9-48415991b5d2.jpg)


***
## GameCube
Pinout

![gamecube_pinout](https://user-images.githubusercontent.com/81721335/199132855-2b81462f-2417-406f-8391-66cdb6987594.png)

* Conexiones acorde a la tabla segun los Pines:


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Oscar/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Oscar/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{text-align:center;
	border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



GPIO | Cord | Pin | Name | USE
-- | -- | -- | -- | --
VIN | GC P1 | 1 | 5v | Power
GPIO 19 | GC P1 | 2 | P1_D | P1 Data
GND | GC P1 | 3 | GND | Power
GND | GC P1 | 4 | GND | Power
GND | GC P1 | Shild | GND | Power



</body>

</html>

![gamecube y esp](https://user-images.githubusercontent.com/81721335/199138276-48db3ca2-6078-445f-815f-a29e20ca8385.jpg)

***


