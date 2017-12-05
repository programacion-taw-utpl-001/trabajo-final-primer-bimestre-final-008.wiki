# PROYECTO FINAL DE BIMESTRE

***

# TEMA:

## Proyecto de Visualización de Datos

***
![LOGO - PYTHON](https://realpython.com/learn/python-first-steps/images/pythonlogo.jpg)

# TEMÁTICA EXTRAIDA DE ECUADOR EN CIFRAS:
## NACIDOS VIVOS 2016

***

![INEC-Nacimientos en Ecuador](http://www.ecuadorencifras.gob.ec/wp-content/uploads/2016/09/boletinBanner-1.jpg)

***


## Objetivo general
Representar gráficamente información para el análisis estadístico de la temática extraida de ECUADOR EN CIFRAS: _"Nacidos Vivos 2016"_ haciendo uso tanto de **pandas** como de **bokeh** y presentarlas en jupyter.

## Marco teórico
* ### Python
Python es un lenguaje de programación poderoso y fácil de aprender. Cuenta con estructuras de datos eficientes y de alto nivel y un enfoque simple pero efectivo a la programación orientada a objetos. La elegante sintaxis de Python y su tipado dinámico, junto con su naturaleza interpretada, hacen de éste un lenguaje ideal para scripting y desarrollo rápido de aplicaciones en diversas áreas y sobre la mayoría de las plataformas.

![python](http://txtbits.com/wp-content/uploads/2012/04/python-logo.png)

* ### Pandas
Es un paquete de Python que proporciona estructuras de datos, Pandas proporciona herramientas que nos permite leer y escribir datos en diferentes formatos: CSV, Microsoft Excel, bases SQL y formato HDF5, seleccionar y filtrar de manera sencilla tablas de datos en función de posición, valor o etiquetas, manipulación de series temporales y hacer gráficas.
![Pandas](https://cdn-images-1.medium.com/max/1600/1*93CVLqnQESmvfOhzvYUgQw.png)

* ### Bokeh
Bokeh es una biblioteca de visualización interactiva de Python que se dirige a navegadores web modernos para su presentación. Su objetivo es proporcionar una construcción elegante y concisa de gráficos novedosos al estilo de D3.js y ampliar esta capacidad con interactividad de alto rendimiento en conjuntos de datos de gran tamaño o de transmisión. Bokeh puede ayudar a cualquiera que desee crear trazados interactivos, cuadros de mando y aplicaciones de datos de manera rápida y fácil.
![Bokeh](https://i1.wp.com/flowingdata.com/wp-content/uploads/2013/11/Bokeh.png?fit=614%2C206&ssl=1)

* ### Jupyter
Jupyter es una aplicación Web que nos permite crear y compartir documentos que contienen código vivo, ecuaciones, textos, visualizaciones, etc. De esta forma se puede crear tutoriales interactivos, donde el lector pueda ir probando y comprobando, sin necesidad de instalar nada en su ordenador, aquellos conceptos o ejercicios que le vamos mostrando.
![Jupyter](http://res.cloudinary.com/dyd911kmh/image/upload/f_auto,q_auto:best/v1508152648/Jupyter-notebook-Definitive-Guide_ul01sa.png)

## Descripción de obtención de la información
![LOGO - ECUADOR EN CIFRAS](https://ecuadorwillana.com/wp-content/uploads/2017/07/maxresdefault.jpg)

De la página ECUADOR EN CIFRAS hemos extraido la información sobre _**Nacidos Vivos 2016**_ que tiene como objetivo ser repesentada o visualizada a traves de las herramientas: Pandas y  Bokeh.
Esta base de datos _**Nacidos Vivos 2016**_ con formato csv, la cual nos facilito el trabajo al momento de representar la información en ** pandas y bokeh**; esta temática constituye todos los hechos vitales de nacidos vivos ocurridos en el país durante el año de investigación e inscritos en el Registro Civil del Ecuador. La información proviene de registros administrativos; para el levantamiento de datos se cuenta con el "Informe Estadístico de Nacido Vivo", el mismo que es diseñado y distribuido por el INEC a cada una de las oficinas del Registro Civil, Jefaturas Provinciales de Estadística del Ministerio de Salud Pública, Hospitales y Clínicas de sectores público y privado del país.

Base de Datos Tomada de la siguiente dirección: [Nacimientos Y Defunciones](http://www.ecuadorencifras.gob.ec/nacimientos-defunciones/)

***

`Formato de la Base de Datos encontrada: csv.`
`Fecha de publicación Base de Datos: 30 de junio del 2017.`
`Version 1.1(año 2016).`
`Idioma: Español.`
![csv](https://scontent.floh1-1.fna.fbcdn.net/v/t34.0-12/24550560_1612204772174097_1017285173_n.png?oh=c683ae03e87a90180384bacd50300001&oe=5A283077)
![datos](https://scontent.floh1-1.fna.fbcdn.net/v/t35.0-12/24650729_1612209288840312_1305926914_o.png?oh=46fa7bc3676bcd66002f311c2c6ade4f&oe=5A29112D)

## Herramientas Utilizadas
1. Instalación Pandas: Extracción de datos, filtro de datos.
![Pandas](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24257589_1607643422630232_107558175_n.png?oh=aff7a8bccfdd1a87e1e4ae602e99e6ab&oe=5A21F0A7)
2. Instalación de Bokeh: Utilización de herramienta para graficar
![Bokeh](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24273080_1607643475963560_2040820472_n.png?oh=d43d67d6c26a173cf97c54e3f26bb67d&oe=5A231324)
3. Instalación de Jupyter: Ejecutor
![Jupyter](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24251757_1607676355960272_873370896_n.png?oh=2d81ea3de399e3a7c4a0ddb23a80cb79&oe=5A223F26)

## Otras herramientas utilizadas
1. Uso de entorno virtual
![entorno](https://scontent.floh1-1.fna.fbcdn.net/v/t34.0-12/24331283_1610701408991100_981301182_n.png?oh=bd836faf76c9122e1aa7f41d824e19f0&oe=5A270791)

## Propuesta de Visualización
* Gráfica 1
![](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24257533_724508811072589_324183763_n.png?oh=788bc14345cd950270049bc2202fac10&oe=5A2377FA)
En la presente gráfica representa el número de bebes hombres y mujeres nacidos vivos en el año 2016. En donde se puede visualizar que en dicho año han nacido más hombres que mujeres, pero su diferencia es poca.

* Gráfica 2
![](https://scontent.fgye1-1.fna.fbcdn.net/v/t35.0-12/24209161_724508801072590_1004262603_o.png?oh=bb315429be740e4a02279b9638bd5ded&oe=5A237E14)
En esta gráfica representa la cantidad de nacimientos que se han registrado por mes en dicho año, en donde se puede visualizar que en los meses Julio, Mayo y Agosto se han registrado mas nacimientos y que el mes de Febrero y Enero son los meses que tienen menos registros.

* Gráfica 3
![](https://scontent.fgye1-1.fna.fbcdn.net/v/t35.0-12/24197249_724508804405923_1999603796_o.png?oh=afe2eefb9c30f012f36fa68057bd0173&oe=5A248831)
En esta grafica se representa la cantidad de inscripciones que se han registrado en 5 provincias que se presentan de manera aleatoria, en donde en cada provincia se especifica el número de inscripciones en tres meses que se han registrado durante ese año. 
Podemos notar que los resultados que muestra la grafica es que en la provincia de Azuay y en los meses de Enero, Diciembre y Septiembre se han registrado más inscripciones.

* Gráfica 4
![](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24282195_724508807739256_2131725623_n.png?oh=562dca78bf8558e88f52fbbaa9caf6f9&oe=5A247288)
En está gráfica se puede ver la edad de las mujeres embarazadas y cual es su nivel de instrucción o educación, el programa genera de manera aleatoria 3 edades que en este caso son 10, 45 y 22 y de la misma manera genera 6 niveles de instrucción que son: Educación Básica, Secundaria, Primaria Centro de Alfabetización, Sin Información, Educación Media Bachillerato. La barra que le pertence a Sin Información significa que las mujeres embarazadas no han dado información acerca de su nivel de educación. 
Podemos notar que según la gráfica, existen más mujeres embarazadas con nivel de instrucción Secundaria, en donde la mayoría tienen 22 años y muy pocas tienen 45 años.

* Gráfica 5
![](https://scontent.floh1-1.fna.fbcdn.net/v/t34.0-12/24824247_725851637604973_2032896408_n.png?oh=5439f4f638379c72e8ca4ec615b1a71e&oe=5A2821E4)
Está gráfica representa la etnia y el estado civil de la madre, en donde se puede visualizar que existen más mujeres embarazadas de etnia mestiza solteras, y pocas mujeres que separadas y sin información.

* Gráfica 6
![](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24740602_726075287582608_1978968716_n.png?oh=94db082f4bd7fcdb9da3680f074bb4d5&oe=5A28D327)
Esta gráfica representa la talla y el peso de cada bebe, en donde podemos notar que más bebes de talla: 50cm pesan 3400g.

## Anexos
 * Código de la primera gráfica
![1](https://scontent.fgye1-1.fna.fbcdn.net/v/t35.0-12/24623672_1093962364074073_1677479052_o.jpg?oh=44f5aadd3f48ece38f404b995c5ed83a&oe=5A2905E2)
 * Código de la segunda gráfica
![2](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24550243_1093962380740738_1207714663_n.jpg?oh=3c9bc67af5590fb5bd47bec88de206b3&oe=5A28B600)

 * Código de la tercera gráfica
![Anexo3](https://scontent.floh1-1.fna.fbcdn.net/v/t35.0-12/24324100_1093962370740739_315878498_o.jpg?oh=a7c0e8159f81648197de70901825b381&oe=5A2689AD)

![3](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24726613_1093962374074072_1457615108_n.jpg?oh=13e005b0c586bf43a52a522ebe4c1995&oe=5A28A233)


 * Código de la cuarta gráfica
![4](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24282376_1093962377407405_1697032276_n.jpg?oh=3d97ab0849ac990270d0b794377214eb&oe=5A290684)

![4](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24204989_1093962350740741_1287287756_n.jpg?oh=64c3dc9f11af3e44d7f46e212552ca50&oe=5A288D20)

* Código de la quinta gráfica
![](https://scontent.fatf1-1.fna.fbcdn.net/v/t34.0-12/24891609_726150447575092_1305069327_n.png?oh=bf268a8e78aebc49da0eb0bbeb5928d4&oe=5A29B05D)

* Código de la sexta gráfica
![](https://scontent.fatf1-1.fna.fbcdn.net/v/t34.0-12/24740375_726150444241759_1468049014_n.png?oh=472bf957a793a98413c196534c9b2333&oe=5A29B7F7)

## Bibliografía 
1. [1] http://docs.python.org.ar/tutorial/3/real-index.html
2. [2] https://pandas.pydata.org/pandas-docs/stable/
3. [3] https://www.datacamp.com/community/blog/bokeh-cheat-sheet-python
4. [4] https://www.datacamp.com/community/tutorials/tutorial-jupyter-notebook


