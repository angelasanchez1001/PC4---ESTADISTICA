# PC4---ESTADISTICA

# Practica Calificada - Sistematizacion y Metodos Estadisticos

## 1. Proposito

Analizar la asociacion entre las horas semanales de practica con R y el puntaje obtenido en una evaluacion de estadistica mediante el coeficiente de correlacion de Pearson.

## 2. Procedencia de los datos

Se utilizaron datos simulados de 11 estudiantes. No corresponden a registros reales de una institucion educativa.

La base contiene las variables:
- id: identificador del estudiante.
- horas: horas semanales de practica con R.
- puntaje: calificacion de estadistica sobre 20 puntos.

## 3. Estructura del proyecto

- analisis.R: script del analisis.
- datos/practica.csv: base de datos original.
- resultados/: archivos generados automaticamente.
- README.md: documentacion.
- .gitignore: archivos excluidos del control de versiones.
- Practica_Calificada_Estadistica.Rproj: proyecto de RStudio.

## 4. Manejo de datos faltantes

Se recibieron 11 registros. El registro E11 presento un valor faltante en la variable puntaje (NA).

Para el analisis de correlacion se utilizaron pares completos, por lo que se analizaron 10 registros y se excluyo E11. No se imputaron valores.

## 5. Analisis estadistico

Se calcularon la media y desviacion estandar muestral de las variables horas y puntaje.

Se elaboro un grafico de dispersion y se aplico la prueba bilateral de correlacion de Pearson con un nivel de significancia de 0.05.

Resultados:
- n = 10
- r = 0.9406
- p = 0.0000508 aproximadamente
- IC 95% = 0.7625 a 0.9862

Interpretacion:

Se encontro una asociacion lineal positiva muy fuerte entre las horas de practica con R y el puntaje de estadistica. Debido a que el valor p es menor que 0.05, se rechaza la hipotesis nula.

Los resultados deben interpretarse considerando que la muestra es pequena y que los datos son simulados. No se puede establecer causalidad.

## 6. Requisitos

- R y RStudio.
- Git instalado.
- Acceso al repositorio de GitHub.

No se requieren paquetes externos para ejecutar el script.

## 7. Pasos para reproducir el analisis

1. Clonar el repositorio.
2. Abrir el archivo .Rproj.
3. Verificar que el proyecto este abierto en su directorio raiz.
4. Ejecutar source("analisis.R").
5. Comprobar que se genere la carpeta resultados con los cuatro archivos solicitados.

## 8. Autores y respuestas individuales


1. ¿Que informacion permite repetir el analisis con los mismos datos y que habria que hacer para estudiar la misma pregunta con datos nuevos?

El archivo original practica.csv, el script analisis.R, la documentacion del README y la informacion de la sesion permiten repetir el analisis con los mismos datos. Para estudiar la misma pregunta con datos nuevos se debe obtener una nueva base, conservar la misma estructura de variables y ejecutar nuevamente el script.

2. ¿Que diferencia hay entre un commit y un pull request, y como ayuda la revision a detectar un problema concreto de reproducibilidad?

Un commit registra un conjunto de cambios en el repositorio, mientras que un pull request propone integrar los cambios de una rama a otra. La revision permite detectar errores como rutas absolutas que impiden ejecutar el script desde una copia nueva del repositorio.



## 9. Verificacion de reproducibilidad

- Commit verificado: [HASH DEL COMMIT]
- Commit final entregado: [HASH FINAL]
- n obtenido: 10
- r obtenido: 0.9406
