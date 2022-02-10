# Visualización y Storytelling

## Elaborado Por

| Nombre             | Apellidos         |
| ------------------ | -----------------:|
| Alejandro          | Murcia Pinilla    |

## MODELADO DE DATOS

### Extracción y Limpieza
Para el modelado de datos, se extrajo y se cargó la base de "Ask A Manager Salary Survey 2021" en Google sheets. Para la limpieza de datos, se hizo de forma manual y medante scripts.

![](https://github.com/al-murci/Storytelling/blob/main/Estructura%20Datos%20Base%20Original.png) 

Para el campo PAIS, se creó una base adicional con los distintos nombres de los paises. Dado que eran al redor de 300 registros, hacer la limpieza manual era sobrellevable.(ver siguiente imagen)

![](https://github.com/al-murci/Storytelling/blob/main/PaisCorregido.png) 

Esta base se creo de tal forma que, usando algun motor de SQL, se pudiera hacer el cruce de la base original con la base corregida. Para ello se usó Google BigQry. 
 
Para el caso de la variable CIUDAD, dado que eran al rededor de 3.000 diferentes descripciones, hacer una limpieza manual es algo tediosa. Sin embargo, se usaron expresiones similares. 

![](https://github.com/al-murci/Storytelling/blob/main/CiudadCorregida.png)

### Bases Adicionales

Se creo tambien una tabla adicional de TASAS con las tasas de cambio a corte de 8 de febrero de 2021 de todas las monedas. La idea con ellas es cruzarlas tambien en un motor de SQL (BigQry) para poder crear una base unica con todos los insumos requeridos.

![](https://github.com/al-murci/Storytelling/blob/main/Tasas.png)

Teniendo ya las tasas, y luego de haberlas cargado en el servidor, seprocede a hacer los JOIN en SQL y así crear los campos SALARIO_ANUAL_PESOS, OTROS_INGRESOSL_PESOS,TOTAL_INGRESOS_PESOS.

### Limpieza/Modificaciones adicionales

En este paso, tambien se hace limpieza mediante escripts de algunas variables como EXPERIENCIA_LABORAL y RAZA.

A continuación se muestra el qry ejecutado:

![](https://github.com/al-murci/Storytelling/blob/main/Qry.png)

### Generación d ela base Final

Ya con estos campos nuevos, la base queda con esta estructura.

![](https://github.com/al-murci/Storytelling/blob/main/Estructura%20Datos%20Base%20Modificada.png) 

### Tablero de control

Después de realizar el modelado de los datos elaboré un dashboard que contiene los siguientes módulos:  

Módulo 1: Contador básico con total de respuestas. Como plus tambien hay una tarjeta con el salario promedio en pesos colombianos de toda la base.

Módulo 2: Mapa el cual se muestra sólo por países. 

Módulo 3: Relación industria y promedio de salario. Se usó la visualización de Tarjeta de Varias filas, combinada con barras horizontales.

Módulo 4: Libre – se hizó una grafica por GENERO, CARGO, MONEDAS,RAZA, NIVEL EDUCATIVO Y EXPERIENCIA LABORAL.

Créditos: Se incluyó a la base de datos la fecha en la que se estrajo la tasa de cambio.

A continuación se muestra el tablero realizado en Power BI con cada uno de los módulos anteriormente enunciados.

![](https://github.com/al-murci/Storytelling/blob/main/Tablero%20Storytelling%20-%20S3_page-0001.jpg) 

[Click Aquí para descargar el .pbix del tablero de Ask A Manager Salary Survey 2021 ](https://github.com/al-murci/Storytelling/blob/main/Tablero%20Storytelling%20-%20S3.pbix)

