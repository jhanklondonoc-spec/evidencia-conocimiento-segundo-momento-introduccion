# Cuestionario: Frameworks de CSS y Metodología BEM

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: Fundamentos de los Frameworks de CSS

* **1.1.** ¿Qué es un **Framework de CSS**? Explícalo con una analogía del mundo real que no sea de programación (por ejemplo, un kit de bloques de construcción, una plantilla para dibujar, etc.) para facilitar su comprensión.
* **1.2.** ¿Qué problemas principales vienen a solucionar los frameworks de CSS en el desarrollo web? Menciona y explica al menos dos ventajas clave de utilizarlos.

**[SOLUCION  PREGUNTA 1
1.1. Un Framework de CSS es como una caja de herramientas y materiales pre-fabricados para construir una casa.
Si imaginamos que queremos  construir una casa desde cero. Podríamos  ir cortando cada tabla, fabricando cada puerta, diseñando cada ventana, pero eso nos tomaría muchísimo tiempo y probablemente algunas cosas no quedarían bien.
Un framework de CSS sería como si nos  dieran una caja con puertas ya hechas en diferentes tamaños, ventanas pre-diseñadas, paneles de pared listos para ensamblar, etc.  solo tendriamos que elegir qué piezas usar y cómo combinarlas para construir la casa. No tendriamos que construir todo desde cero, pero aún así puedes personalizar cómo se ve al final.
En el desarrollo web, en vez de escribir todo el código CSS línea por línea para hacer botones, menús, o que la página se vea bien en celulares, el framework ya trae esos estilos listos. Tú solo los usas y adaptas según lo que necesites.

1.2. Los frameworks de CSS solucionan varios problemas que son bastante comunes:

Ahorro de tiempo: Escribir CSS para todo puede ser súper tedioso. Por ejemplo, hacer que una página se vea bien tanto en computadora como en celular (lo que llaman diseño responsivo) requiere escribir un montón de código. Con un framework ya tienes eso resuelto, solo aplicas las clases que ellos te dan y listo. Es como cuando usas una calculadora en vez de hacer las operaciones a mano.
Consistencia en el diseño: Cuando estás empezando , a veces pones un botón de un color, luego otro botón de otro color diferente y al final la página se ve toda desorganizada. Los frameworks traen estilos predefinidos que hacen que todo se vea uniforme y profesional. Todos los botones tienen el mismo estilo, los espaciados son parejos, los colores combinan... básicamente te ayudan a que no se vea como si 5 personas diferentes hubieran trabajado en la misma página.]**

---

### Pregunta 2: Bootstrap CSS - El Ecosistema Basado en Componentes

* **2.1.** Describe la filosofía principal de **Bootstrap**, centrada en **componentes pre-diseñados** (component-based).
* **2.2.** Investiga en la documentación de Bootstrap y crea una lista con **10 clases** fundamentales. Incluye el nombre de la clase y una breve definición de lo que hace. (Ej: `.container` - Centra y ajusta el ancho del contenido). Procura que la lista incluya clases de layout (grid), componentes y utilidades.
* **2.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Bootstrap en un proyecto.

**[ RESPUESTA PREGUNTA 2
    2.1. La filosofía de Bootstrap se basa en  componentes ya listos para usar, como si fueran piezas de lego. En vez de diseñar cada elemento desde cero, Bootstrap ya trae cosas como botones, menús de navegación, tarjetas, formularios y más, todos con estilos que ya se ven bien.
Es como cuando se arma algo con piezas prefabricadas - no tienes que moldear cada pieza desde cero, solo las tomas y las ensamblas como necesites. Todos estos componentes están diseñados para que funcionen bien juntos y se vean coherentes, entonces tu página web no termina pareciendo un frankenstein de estilos diferentes.

2.2.  10 clases fundamentales de Bootstrap:

.container - Crea un contenedor que centra el contenido y le pone un ancho máximo para que no se estire demasiado en pantallas grandes.
.row - Define una fila dentro del sistema de grid, donde puedes colocar columnas para organizar el contenido horizontalmente.
.col - Crea una columna que se ajusta automáticamente dentro de una fila, sirve para dividir el espacio en partes.
.btn - Convierte un botón o enlace en un botón con el estilo básico de Bootstrap, se ve más profesional que un botón normal.
.navbar - Crea una barra de navegación, ese menú que ves arriba en muchas páginas web con los enlaces principales.
.card - Hace una tarjeta (como una caja) donde puedes poner contenido como imágenes, texto o botones de forma organizada.
.d-flex - Activa flexbox en un elemento, que es una forma más fácil de alinear y distribuir elementos dentro de un contenedor.
.text-center - Centra el texto horizontalmente, útil para títulos o párrafos que quieres que estén en el medio.
.mb-3 - Añade un margen en la parte de abajo (margin-bottom) del elemento, el número indica qué tan grande es el espacio.
.img-fluid - Hace que una imagen sea responsiva, o sea que se ajuste al tamaño de la pantalla sin desbordarse.

2.3. Ventajas y desventajas de Bootstrap:

Ventajas:

Rapidez para desarrollar: puedes armar una página decente en poco tiempo porque no tienes que estar escribiendo CSS para cada cosa. Solo se ponen las clases y ya tienes algo que funciona y se ve bien.
Funciona en todos los dispositivos: Bootstrap ya tiene todo configurado para que tu página se vea bien en celular, tablet o computadora. No tienes que estar haciendo mil pruebas ni escribiendo media queries (que todavía no las entiendo muy bien la verdad).

Desventajas:

Muchas páginas se ven parecidas: Como mucha gente usa Bootstrap y usa los mismos componentes, a veces se siente que todas las páginas se parecen. Es como cuando todos en clase usan la misma plantilla de PowerPoint, se nota.
El archivo es pesado: Bootstrap trae un montón de código, incluso cosas que probablemente no vas a usar en tu proyecto. Esto hace que tu página tarde un poquito más en cargar, aunque dicen que hay formas de optimizarlo pero aún no llego a esa parte.]**

---

### Pregunta 3: Tailwind CSS - El Enfoque "Utility-First"

* **3.1.** Describe la filosofía **"Utility-First"** (clases de utilidad) de **Tailwind CSS** y en qué se diferencia fundamentalmente del enfoque de Bootstrap.
* **3.2.** Investiga en la documentación de Tailwind y crea una lista con **10 clases** de utilidad. Incluye el nombre de la clase y el estilo CSS que aplica. (Ej: `.text-center` - Aplica `text-align: center;`). Procura que la lista incluya clases para manejo de colores, espaciado, tipografía y flexbox.
* **3.3.** Basado en tu investigación, menciona dos **ventajas** y dos **desventajas** claras de usar Tailwind CSS en un proyecto.

**[ESPACIO PARA TU RESPUESTA 3]**

---

### Pregunta 4: BEM - Organizando CSS Puro

* **4.1.** ¿Qué es la metodología **BEM** (Block, Element, Modifier)? Explica con tus propias palabras qué representa cada una de sus partes (Bloque, Elemento y Modificador).
* **4.2.** ¿Qué problema clave viene a solucionar BEM en el desarrollo con CSS puro? ¿Cómo ayuda a prevenir colisiones de estilos y a hacer el código más mantenible?
* **4.3.** Muestra un ejemplo de código HTML y CSS para un componente de "tarjeta de producto" (`product-card`) utilizando la sintaxis BEM. El bloque debe tener elementos como un título, una imagen y un botón, y el botón debe tener un modificador para un estado primario (ej. `product-card__button--primary`).

**[ESPACIO PARA TU RESPUESTA 4]**

---

### Pregunta 5: Frameworks y CSS Puro - Conflictos y Convivencia

* **5.1.** ¿Es posible usar hojas de estilos personalizadas (CSS puro) junto a un framework? Explica las implicaciones y el orden en que deberían cargarse los archivos CSS en el HTML.
* **5.2.** Investiga sobre la **especificidad de CSS**. ¿Qué es y cómo puede generar conflictos al intentar sobreescribir un estilo de un framework? ¿Qué regla de estilo es más específica: la de una clase del framework (ej. `.btn-primary`) o una regla que tú escribas en tu CSS (ej. `#mi-boton-especial`)?
* **5.3.** ¿Es técnicamente posible y/o recomendable usar Bootstrap, Tailwind CSS y una hoja de estilos propia en un mismo proyecto? Argumenta sobre los posibles conflictos (ej. reseteo de estilos, colisión de nombres de clases) y problemas de rendimiento que esto podría causar.

**[ESPACIO PARA TU RESPUESTA 5]**

---

### Pregunta 6: Comparación y Veredicto Final

* **6.1.** Crea una comparativa simple que resuma las diferencias clave entre Bootstrap, Tailwind CSS y una metodología como BEM para CSS puro. Considera al menos los siguientes criterios: **Curva de Aprendizaje**, **Nivel de Personalización**, **"Limpieza" del HTML** y **Velocidad de prototipado**.
* **6.2.** ¿En qué tipo de proyecto recomendarías usar **Bootstrap**? ¿En cuál **Tailwind CSS**? ¿Y en cuál optarías por **CSS Puro + BEM**? Justifica tu respuesta basándote en las fortalezas y debilidades de cada enfoque.

**[ESPACIO PARA TU RESPUESTA 6]**