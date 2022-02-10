# Visualización y Storytelling

## Elaborado Por

| Nombre             | Apellidos         |
| ------------------ | -----------------:|
| Alejandro          | Murcia Pinilla    |

## MODELADO DE DATOS

Para el modelado de datos, se extrajo y se cargó la base de "Ask A Manager Salary Survey 2021" en Google sheets. Para la limpieza de datos, se hizo de forma manual y medante scripts.

![](https://github.com/al-murci/Storytelling/blob/main/Estructura%20Datos%20Base%20Original.png) 

Para el campo PAIS, se creó una base adicional con los distintos nombres de los paises. Dado que eran al redor de 300 registros, hacer la limpieza manual era sobrellevable.(ver siguiente imagen)

![](https://github.com/al-murci/Storytelling/blob/main/PaisCorregido.png) 

Esta base se creo de tal forma que, usando algun motor de SQL, se pudiera hacer el cruce de la base original con la base corregida. Para ello se usó Google BigQry. 
 
Para el caso de la variable CIUDAD, dado que eran al rededor de 3.000 diferentes descripciones, hacer una limpieza manual es algo tediosa. Sin embargo, se usaron expresiones similares. 

![](https://github.com/al-murci/Storytelling/blob/main/CiudadCorregida.png)

Limpiar los campos de “Country” y “City” para homogenizar los nombres de los lugares. 

Crear 2 campos nuevos: “salario_anual” y “compensaciones” convirtiendo sueldos y compensaciones a Pesos Colombianos basados en la tasa de cambio del día que hacen el ejercicio. 

Crear un campo adicional sumando salario anual y compensaciones en pesos colombianos.  



![](https://github.com/al-murci/Storytelling/blob/main/Estructura%20Datos%20Base%20Modificada.png) 

![](https://github.com/al-murci/Storytelling/blob/main/Tablero%20Storytelling%20-%20S3_page-0001.jpg) 

[Click Aquí para descargar el .pbix del tablero de Ask A Manager Salary Survey 2021 ](https://github.com/al-murci/Storytelling/blob/main/Tablero%20Storytelling%20-%20S3.pbix)

