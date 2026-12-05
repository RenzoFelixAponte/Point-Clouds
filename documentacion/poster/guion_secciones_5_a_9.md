# Guion para leer en voz alta: secciones 5 a 9

*(Lo que está en cursiva entre paréntesis es para ti: no se lee. Haz una pausa en cada línea en blanco.)*

---

## Para empezar

Gracias. Ya vieron cómo está armado el sistema. Ahora les cuento qué pasó cuando lo medimos y, sobre todo, qué significa cada número.

Antes, una idea rápida para leer los resultados. La medida principal es el IoU. Para cada clase compara la zona que predijo el modelo con la zona real y mide cuánto se solapan. Si el IoU es 50 %, no quiere decir que acierta la mitad de los puntos: quiere decir que las dos zonas se solapan en la mitad de lo que ocupan juntas. El mIoU es el promedio de las clases, y todas pesan igual. Por eso una clase pequeña que falla, como la columna, baja el promedio tanto como una grande.

Además, aquí el modelo no tiene etiquetas: descubre grupos por su cuenta y después los emparejamos con las clases reales. Le pedimos ocho grupos, eso es la K igual a ocho, para cinco clases.

Y como el agrupamiento empieza al azar, repetimos todo con diez semillas y reportamos la media y la desviación. La regla es simple: si una diferencia es más pequeña que la desviación, no la podemos llamar mejora.

---

## 5. Resultados de los cuatro modelos

*(Señala el gráfico de barras.)*

Comparamos cuatro modelos que cambian una sola cosa: el descriptor con el que se arman los prototipos. M2 usa solo la parte semántica de HyperNCD. M3 usa solo Sonata. M4 base es HyperNCD tal como se publicó, con su descriptor geométrico. Y M4 híbrido es nuestra propuesta, donde cambiamos ese descriptor geométrico por Sonata. Si nuestra hipótesis es correcta, M4 híbrido tiene que superar a M4 base por más que la desviación.

*(Señala la tabla de diez semillas.)*

El primer resultado es el más fuerte. El mismo M2 pasa de 35,9 a 48,4 % solo por cambiar los datos de entrenamiento: de SemanticPOSS, que son calles, a ArCH, que es patrimonio. Son 12,5 puntos, unas diez veces la desviación, así que es una mejora real. Nos dice que el tipo de datos con que se entrena pesa más que el diseño del modelo: un modelo que aprendió en calles no sabe qué es una cúpula.

Después está Sonata solo. Sin haber visto nunca patrimonio llega a 45,4 %, lo que muestra que su representación es muy general. Pero su desviación es de más o menos 8,5 puntos: según la semilla, puede dar 37 o 54 %. Solo, es inestable.

Cuando intentamos adaptar Sonata a la Catedral, empeoró 11 puntos. La razón está en el rango efectivo, que indica en cuántas direcciones se reparte la información del descriptor. Bajó de 97,7 a 64,3, es decir, se perdió cerca de un tercio de la diversidad. Esto pasó porque entrenamos con una sola escena por paso, y así el modelo no tiene suficientes ejemplos para comparar y termina simplificándose.

Ahora, el número de la hipótesis. M4 híbrido llega a 52,5 %. Hay dos buenas noticias: supera a sus dos partes por separado, lo que dice que las ramas se complementan, y además baja la inestabilidad de Sonata de 8,5 a 2,5. Pero frente a M4 base, que tiene 51,4, la diferencia es de 1,1 puntos, menor que la desviación. Siendo honestos, estadísticamente empatan.

Para saber si el problema era la forma de juntar los descriptores, probamos 39 maneras distintas de fusionarlos. Ninguna le ganó a la más simple. Lo que sí vimos es que, cuando la rama semántica es débil, Sonata la rescata hasta 18 puntos. O sea, Sonata ayuda mucho cuando hace falta, y poco cuando la otra rama ya funciona bien.

---

## 6. Qué pasa en cada clase

*(Señala la tabla de IoU por clase. Las filas son M3 con Sonata original, M2 entrenado con ArCH y M4 con los dos.)*

El promedio esconde algo interesante: cada modelo es bueno en clases distintas.

Empecemos por M3, que usa solo Sonata original, sin adaptar. Es excelente en la cúpula, con 80,5 % de IoU y 97,4 % de precisión. Eso quiere decir que de cada cien puntos que M3 llama cúpula, noventa y siete lo son. Sonata reconoce muy bien las superficies curvas y continuas. Pero en el arco M3 cae a 18,7 %, porque el arco también es curvo y lo confunde con la cúpula o con la pared.

Ahora M2, que es HyperNCD entrenado con ArCH. Este modelo sí aprendió qué es un arco y sube a 48 % en esa clase.

Y M4, que junta M2 entrenado con ArCH y Sonata original, logra el mejor resultado en pared, con 74,2 %.

Pero esa fusión también tiene un costo. El recall de la cúpula, que dice cuántos puntos de cúpula encuentra el modelo, baja de 82,3 % en M3 a 46,7 % en M4. Se pierde más de la mitad de la cúpula que Sonata solo sí encontraba. Nuestra lectura es que, al mezclar las dos ramas sin entrenarlas juntas, M4 no sabe cuándo confiar en cada una.

La columna es la clase más difícil en M2, M3 y M4: entre 22 y 29 % en los tres. El problema no es que no se vea, sino que se le pegan puntos de la pared y del arco que la rodean, porque es una pieza delgada.

*(Señala la fila de la sonda lineal.)*

Y este es para nosotros el resultado más importante. La sonda lineal no es un quinto modelo: es un clasificador muy simple que ponemos encima del descriptor de Sonata, sin modificarlo, solo para medir cuánta información de clase contiene. Llega a entre 70 y 91 % en las cinco clases. Eso demuestra que Sonata sí sabe distinguir arco, columna, cúpula, pared y techo. Entonces la distancia entre el 80 % de la sonda y el 52,5 % de M4, unos 28 puntos, no es información que falte: es información que está ahí y que el agrupamiento sin etiquetas de M4 todavía no aprovecha. Ese es nuestro margen de mejora.

---

## 7. El umbral de 70 % y por qué unas clases cuestan más

*(Señala las barras y la línea del 70 %.)*

Elegimos un umbral de 70 % porque es el nivel que alcanzan los métodos entrenados con etiquetas: las clases principales en ArCH, nuestra sonda lineal y Sonata en interiores. Llegar al 70 % sin etiquetas quiere decir estar al nivel de un método supervisado, y eso es lo que se necesita para usar el resultado en un modelo BIM.

Con nuestra mejor configuración, la pared llega a 71,9 % y ya supera el umbral. El techo llega a 68, a solo dos puntos, prácticamente en el límite. La cúpula, el arco y la columna todavía están lejos. Aun así, si comparamos con la peor configuración, la columna pasa de 13 a 28 %: elegir bien las ramas duplica el resultado en las clases difíciles.

*(Señala la tabla de la derecha.)*

Lo más interesante es que estos errores no son al azar. La dificultad sigue al tamaño de cada clase en la escena, con una correlación de más 0,9: la pared, que ocupa el 15 % de los puntos, es la mejor, y la columna, con menos del 3 %, es la peor. El agrupamiento favorece lo que más abunda. Y la correlación con la linealidad, que mide qué tan alargada es una forma, es de menos 0,9: las piezas más delgadas, columna y arco, son las que peor salen, porque las regiones cúbicas de 75 centímetros las cortan y las mezclan con lo que tienen alrededor.

Esto es importante porque, si el error es predecible y tiene una causa, se puede corregir.

---

## 8. Conclusiones

Para cerrar, sobre los objetivos. El primero se cumplió: integramos Sonata en HyperNCD sin entrenarlos juntos, y corre en 68 a 80 segundos en CPU, o sea, en una computadora sin tarjeta gráfica. El segundo también se cumplió: comparamos los cuatro modelos con el mismo protocolo y diez semillas, así que podemos separar lo real del ruido. El tercero se cumplió en parte, porque con una sola escena etiquetada no podemos fijar un rango de operación general.

Sobre la hipótesis: cambiar el descriptor geométrico por Sonata es viable y hace el resultado más estable, pero una mejora de 1,1 puntos no se puede medir con confianza. Por eso la hipótesis todavía no se confirma. Tampoco se descarta: ya sabemos por qué no se cumplió.

Y ese es el diagnóstico, en tres ideas. Primero, el tipo de datos de entrenamiento pesa más que el descriptor: ArCH dio 12,5 puntos y Sonata, 1,1. Segundo, Sonata tiene la información, porque la sonda llega a 80 %. Y tercero, lo que falta es aprovecharla, porque el agrupamiento se queda en 52,5. El problema está en cómo usamos Sonata, no en lo que contiene.

---

## 9. Plan para PFC II

Por eso, el plan de PFC II ataca justamente esas causas.

Primero, aprender la fusión: entrenar juntas las dos ramas para cerrar esos 28 puntos que hay entre la sonda y nuestro modelo.

Segundo, cambiar las celdas fijas de 75 centímetros por regiones que se adapten a la forma de cada pieza, para dejar de cortar las columnas y los arcos.

Tercero, volver a adaptar Sonata, ahora con al menos cuatro escenas por paso en el clúster Khipu, para que no pierda diversidad como pasó antes.

Y cuarto, evaluar en más zonas de la Catedral, como el patio y la nave, para completar el tercer objetivo y exportar el resultado como sólidos 3D hacia BIM.

---

## Cierre

En resumen: integramos Sonata en HyperNCD y lo medimos con rigor. La mejora todavía empata con la base, pero demostramos que la información está y entendemos por qué aún no se aprovecha, y eso define el camino de PFC II. Todo el código y un visor 3D están en el QR. Muchas gracias, quedamos atentos a sus preguntas.

---

## Si te preguntan

**¿Qué aporta la tesis si la mejora está dentro del ruido?**
Aporta tres cosas: una integración que funciona sin entrenamiento conjunto, un protocolo con diez semillas que distingue una mejora real de una aparente, y un diagnóstico con números que muestra que el problema está en la fusión y no en Sonata.

**¿La sonda lineal no es trampa, si usa etiquetas?**
No, porque no es parte del método. Es un instrumento de medición: nos dice hasta dónde podría llegar el descriptor.

**¿Qué es el rango efectivo?**
Indica en cuántas direcciones se reparte la información. Vale 1 si todo apunta en una sola dirección y 1088 si se reparte por igual. Que haya bajado de 97,7 a 64,3 quiere decir que el descriptor perdió diversidad.

**¿Por qué ocho grupos si hay cinco clases?**
Porque una clase grande, como la pared, tiene variaciones dentro de ella. Pedir más grupos y luego emparejarlos evita mezclar clases distintas.

**¿Funciona en otro edificio?**
Todavía no lo podemos afirmar, porque tenemos una sola escena etiquetada. Es la principal limitación y por eso está en el plan de PFC II.
