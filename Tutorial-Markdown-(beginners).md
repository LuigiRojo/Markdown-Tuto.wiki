# Tutorial Markdown

Hola, Bienvenido a tu Tutorial de Markdown. Aqui entramos en mas detalle acerca de como usar Markdown y las diferentes funciones que tiene.


Pero primero antes de todo eso, hagamos dos preguntas **¿Porque Markdown?** y **¿Que es Markdown?**


### **¿Porque Markdown?**

Markdown es una gran herramienta para crear fácilmente archivos de texto formateados que se muestran en una variedad de plataformas. Es popular entre los redactores técnicos por su facilidad de uso y su curva de aprendizaje relativamente corta.


### **¿Que es Markdown?**

Markdown es un lenguaje de marcado liviano para crear texto formateado, como un lenguaje de marcado diseñado para ser fácil de leer en su formato de código fuente. Markdown se usa ampliamente para blogs y mensajería instantánea, y también se usa en foros en línea, software colaborativo, páginas de documentación y archivos Léame.

Con esto ya dicho vamos a empezar de llenos con los titulos.


# Titulos
## Titulos
###### Titulito (jiji ta chikito)

Para realizar titulos se necesita utilizar el symbolo (#) seguido de un espacio y escribir lo que deseamos de titulo, mientras mas (#) tenemos.
#### mas
##### chikito
###### se pone.

# **Estilos** *de* ~~*Letra*~~

Existen varios estilos de letra como negrita, cursivo, tachado, subindice, superindice entre otros. Aqui abajo dejo una tabla con las sintaxis para cada una de los estilos de letras disponibles

|                           Estilos                          |     Sintaxis     | Shortcuts |     Resultado       |
|------------------------------------------------------------|------------------|-----------|---------------------|
|                           Negrita                          | ** ** o __ __    | Ctrl + B  |     **Markdown**    |
|                           Cursiva                          |   * * o _ _      | Ctrl + I  |       _Markdown_    |
|                           Tachado                          |     ~~ ~~        | No tiene  |       ~~Markdown~~  |
|                   Negrita y cursiva anidada                | ** ** y _ _      | No tiene  |       **_Markdown_**|
|                   Todo en negrita y cursiva                |    *** ***       | No tiene  |       ***Markdown***|
|                          Subindice                         |  `<sub> </sub>`  | No tiene  | <sub>Markdown</sub> |
|                         Superindice                        |  `<sup> </sup>`  | No tiene  | <sup>Markdown </sup>|

# Citas de Texto
Para realizar citas de texto primero que todo necesitamos el simbolo para activar la funcion, el simbolo que se utiliza es el siguiente (>). Con este operador podemos realizar citas de la siguiente manera.
> De esta manera podemos como al aplicar el operador queda el resultado del mismo lo cual ayuda a resaltar como si fuese una nota extra a lo que se dice.

# Citas de Codigo
Para realizar este otro tipo de cita se utiliza el operador ( ` ) esto nos permite realizar citas como esta:

Ej: `variable` ; `sentencia`

Como se puede ver esto nos sirve como herramienta y esta nos permite ser un poco mas modulares con los que escribimos y podemos resaltar tanto como una oracion como una palabra hasta una letra. Esto no viene como herramienta muy util ya que podemos crear como una burbuja dentro del Markdown en donde podemos escribir texto con sus sintaxis y comandos sin que tomen efecto.

# Modelos de Color Soportados

El uso de estos modelos es mas que todo para resaltar colores dentro de una oracion al momento de ver un modelo de color tanto escrito en hexadecimal, RGB o HSL (Hue, Saturation, Lightness) en español (matiz, saturación, luminosidad) y para ver la previsualizacion de estos modelos de colores se utiliza el simbolo ( ` ), para activar la previsualizacion del color.
>Ejemplo

| Color  |      Sintaxis       |       Ejemplo           |
|:------:|:-------------------:|:-----------------------:|
|  HEX   |     \`#ffffff `     |      `#ffffff`          |
|  RGB   |     \`rgb(R,G,B)`   |    `rgb(9, 105, 218)`   |
|  HSL   |     \`hsl(H,S,L)`   |  `hsl(212, 30%, 60%)`   |

# Hipervinculo o Links

Con los links se puede crear links que sea en linea y eso lo hacemos colocando corchetes a los  lados [ ] y luego colocando el link entre parentesis ( ), esto nos permite que en los corchetes podamos colocar lo que deseamos que sea visualizado como [por ejemplo esto :D (haz click aqui).](https://www.youtube.com/watch?v=dQw4w9WgXcQ&pp=ygUJcmljayByb2xs)

Asi se usan los links :D

# Hipervinculos Relativos

Dentro de Markdown existen formas en las que podemos linkear archivos ya renderizados en Markdown, como hipervinculos y los hacemos de la misma manera como hariamos para los hipervinculos en linea que es utilizando [ ] ( ). Con estos operadores realizamos lo mismo como para el caso anterior. 

Mira este ejemplo que dejo para que se logre entender de manera mas sencilla. 

[Ejemplo](vscode/hiper_secc.md)

````
[Ejemplo](vscode/hiper_secc.md)
````
Adjunto el codigo para ver como se crea el archivo.

Ademas, GitHub o VS code transformará automáticamente su enlace relativo o ruta de imagen según la rama en la que se encuentre actualmente, para que el enlace o ruta siempre funcione. La ruta del enlace será relativa al archivo actual. Los enlaces que comienzan con ( / ) serán relativos a la raíz del repositorio. Puede utilizar todos los operandos de enlace relativos, como ( ./ ) y ( ../ ).

# Imagenes

Existen maneras de como desplegar imagenes dentro de Github o VS code y es con dos operadores que serian. El nuevo el cual es ( ! ) y el otro son los mismos que usamos para los hipervinculos que son [ ] ( ). Asi mismo los corchetes y los parentesis.

![foto kirby](https://i.pinimg.com/280x280_RS/d9/a0/ba/d9a0ba69038f495276d96be701156bda.jpg) [![foto kirby](https://i.pinimg.com/280x280_RS/d9/a0/ba/d9a0ba69038f495276d96be701156bda.jpg)](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.pinterest.com.mx%2Fm12516785%2F&psig=AOvVaw3tDMhoE1mwbm3ud_QcRmUT&ust=1711133350617000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCIiBtN6YhoUDFQAAAAAdAAAAABAE)

Aqui podemos ver una foto de kirby y este es el codigo de como agregarlo.

Aqui dejo anexado el codigo para colocar las dos imagenes que coloque con o sin link.

````
![foto kirby](https://i.pinimg.com/280x280_RS/d9/a0/ba/d9a0ba69038f495276d96be701156bda.jpg) 
[![foto kirby](https://i.pinimg.com/280x280_RS/d9/a0/ba/d9a0ba69038f495276d96be701156bda.jpg)](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.pinterest.com.mx%2Fm12516785%2F&psig=AOvVaw3tDMhoE1mwbm3ud_QcRmUT&ust=1711133350617000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCIiBtN6YhoUDFQAAAAAdAAAAABAE)
````

# Listas

Para hacer listas desordenas se realiza precediendo alguno de estos tres tipos de simbolos ( - ), ( * ), ( + )

Ejemplo:
- Cafe
- Agua
- Fruta

``````````````````````````````
Ejemplo:
- Cafe
- Agua
- Fruta
``````````````````````````````
Para entonces realizar una lista ordenada con numeros se coloca precediendo con un numero y punto seguido a cada texto que querramos enlistar.

1. Cafe
2. Agua
3. Fruta
````````````````````
1. Cafe
2. Agua
3. Fruta
````````````````````
## Lista Anidadas

Podemos realizar lista anidadas realizando una indentacion una o mas listas debajo de cada texto de la siguiente manera:

![Ejemplo](https://docs.github.com/assets/cb-7202/mw-1440/images/help/writing/nested-list-alignment.webp)

Como se ve en la imagen colocamos cualquiera de estos simbolos precedidos ( - ) , ( * ) , ( + ) del texto que queremos enlistar de manera anidada, pero colocando estos simbolos justo debajo de la primera letra del texto que esta en la parte de arriba. En resumen estamos realizando una indentacion con los simbolos ya mencionados solo que estos simbolos estan incluidos dentro de nuestra indentacion.

De manera que se ve de la siguiente manera:

1. Primer Texto
   - Segundo Texto
     - Tercer Texto
       -  Quinto Texto

``````````````````````
1. Primer Texto
   - Segundo Texto
     - Tercer Texto
       -  Quinto Texto
``````````````````````

De esta manera podemos ver como sucesivamente se van creando los textos anidados.

# Seccion Expandible
Dentro de Markdown se puede crear secciones expandibles en el documento de Markdown para eso se puede utilizar la funcion _details_ de la siguiente manera:

````
<details>
<summary> Nombre de la Pestaña </summary>
{Aqui se escribe lo que deseamos escribir en esa seccion.}
</details>
````
<details>
<summary> Seccion ejemplo </summary>
Escribe aqui lo que necesites :D
</details>
<br/>
Podemos tambien crear una seccion expandible que puede esta abierta ya por defecto y que entonces solo tengas que cerrarla. Esto se puede realizar de la siguiente manera.

````
<details open>
<summary> Nombre de la pestaña </summary>

{Aqui se escribe lo que deseamos escribir en esa seccion.}

</details>
````
<details open>
<summary> Seccion Ejemplo 2</summary>

{Aqui se escribe lo que deseamos escribir en esa seccion.}

</details>

# Tablas
Hacer tablas es bien intuitivo de manera rapida y general se utilizan estos tres simbolos ( | ) , ( - ) y ( : )

Estos dos simbolos ( | ) , ( - ) son para generar las filas y las columnas de la tabla. Adicional a lo ya mencionado tambien se usa el simbolo de ( : ) para centrar el texto, moverlo hacia la izquierda o derecha. Realizare un ejemplo para que esto se logre apreciar de una mejor manera.

>Ejemplo

Miremos la siguiente tabla:

| Color  |      Sintaxis       |       Ejemplo           |
|:------:|:-------------------:|:-----------------------:|
|  HEX   |     \`#ffffff `     |      `#ffffff`          |
|  RGB   |     \`rgb(R,G,B)`   |    `rgb(9, 105, 218)`   |
|  HSL   |     \`hsl(H,S,L)`   |  `hsl(212, 30%, 60%)`   |


````
| Color  |      Sintaxis       |       Ejemplo           |
|:------:|:-------------------:|:-----------------------:|
|  HEX   |     \`#ffffff `     |      `#ffffff`          |
|  RGB   |     \`rgb(R,G,B)`   |    `rgb(9, 105, 218)`   |
|  HSL   |     \`hsl(H,S,L)`   |  `hsl(212, 30%, 60%)`   |
````
Si se logra ver en el codigo para crear la tabla utilize dos simbolos de ( : ) a los extremos de cada columna esto para indicar que deseaba el contenido de la tabla centreado.

De la misma manera se puede hacer para llevar el texto a la izquierda como a la derecha.
| Color  |      Sintaxis       |       Ejemplo           |
|:------|:-------------------|:-----------------------|
|  HEX   |     \`#ffffff `     |      `#ffffff`          |
|  RGB   |     \`rgb(R,G,B)`   |    `rgb(9, 105, 218)`   |
|  HSL   |     \`hsl(H,S,L)`   |  `hsl(212, 30%, 60%)`   |
````
| Color  |      Sintaxis       |       Ejemplo           |
|:-------|:--------------------|:------------------------|
|  HEX   |     \`#ffffff `     |      `#ffffff`          |
|  RGB   |     \`rgb(R,G,B)`   |    `rgb(9, 105, 218)`   |
|  HSL   |     \`hsl(H,S,L)`   |  `hsl(212, 30%, 60%)`   |
````
Como podemos apreciar el texto se movio a la izquierda y concuerda de que ( : ), este a la izquierda en la columna. Podemos concluir que en la posicion en donde este los ( : ), nos mueve el texto hacia esa direccion dentro de la tabla para cada columna.

# Datos Utiles
Existen ciertas cosas que no se puede utilizar dentro de VS code asique dejare links por si quieren saber como usar ciertas cosas adicionales dentro de Github o otros entornos de editor de texto que acepten Markdown.

[Quickstart for writing on GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github#adding-an-image-to-suit-your-visitors)

[Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#task-lists)

[Markdown-Tutorial](https://github.com/luong-komorebi/Markdown-Tutorial/blob/master/Translation:Spanish.md)

[Markdown, Curso Práctico para principiantes y desarrolladores](https://www.youtube.com/watch?v=oxaH9CFpeEE)

Adicional a esto paginas que complementan lo hablado en los links de arriba.

[emoji-cheat-sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)
