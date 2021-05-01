# Función Día de Cumpleaños
La función calcula el día corrido del año asociado a la fecha de cumpleaños ingresada. Recibe el dato de fecha en el siguiente formarto DD/MM/AAAA.

## Dependencias
Librerias (Python): datetime

`import datetime`

## Ejemplo

simple_func("17/10/1977")


## Código fuente

El código fuentes se encuentra disponible en: [Código fuente](https://colab.research.google.com/drive/1G8oSjev6IS1QKSRJfzEp0IIIXpYoT-0v#scrollTo=Us6Pk_nQfrTq)

## Funciones relacionadas
Edad de persona a partir de la fecha de nacimiento. [Código](https://www.lawebdelprogramador.com/foros/Python/1647875-Edad-de-persona-a-partir-de-la-fecha-de-nacimiento.html#i1647905)

## Información relacionada
Documentación de manejo de fechas en python. [Fechas Python](https://codigofacilito.com/articulos/fechas-python)

## Salidas
La salida se representa con el mensaje: "Su cumpleaños es en" más el mes en inglés "October" y el número calculado según la fecha, como se muestra a continuación:

> Su cumpleaños es en October
> 168

## Errores comunes

**Definir la función previo a su llamado**

`NameError                                 Traceback (most recent call last)`
`<ipython-input-1-c81a3f294952> in <module>()`
 `----> 1 simple_func("17/10/1977")`

`NameError: name 'simple_func' is not defined`

**Usar los separadores definidos en la documentación**
en este caso se uso "-" y el error es:

` ---------------------------------------------------------------------------`
 `ValueError                                Traceback (most recent call last)`
 `<ipython-input-4-52b35e9325d4> in <module>()`
 `----> 1 simple_func("17-10-1977")`

 `<ipython-input-2-a66275fe5133> in simple_func(fecha)`
       `4 `
       `5 def simple_func(fecha: str ) -> int:`
 `----> 6   day, month, year = fecha.split("/")`
       `7   today = datetime.datetime.today()`
       `8   bday = datetime.datetime.strptime(f"{day}/{month}/{today.year}", '%d/%m/%Y')`

 `ValueError: not enough values to unpack (expected 3, got 1)`



