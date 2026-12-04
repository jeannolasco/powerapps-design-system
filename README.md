# Power Apps · Design System responsive

Sistema de diseño para **apps canvas de Power Apps**: una paleta por **#hex**, escalas de tonos que se calculan solas, tipografía y espacios según el tamaño de pantalla, y **4 modelos de pantalla** listos para laptop, tablet y celular.

> Responsive design system for Power Apps canvas apps: hex-based palette with auto-generated tones, screen-size typography and four reusable screen layouts, built with named formulas (`App.Formulas`), AutoLayout containers and modern controls.

![Modelo B en laptop y celular](docs/img/portada.png)

---

## ¿Por qué este sistema?

Después de construir varias apps en producción, vi que el problema no era la lógica, sino la falta de un estándar visual:

- Cada pantalla tenía sus propios colores escritos a mano en cada control, por ejemplo `RGBA(0, 175, 170, 1)` o, el que más usaba, `ColorValue("#1D3557")`. Cambiar un color significaba editar decenas de controles.
- Los tamaños de letra y los márgenes variaban entre pantallas de la misma app.
- Las posiciones fijas (X e Y) se veían bien en la laptop, pero en el celular los controles se cortaban o se encimaban.

Por eso definí un sistema donde **todo lo visual se decide una sola vez**, en `App.Formulas`, y las pantallas solo usan esos nombres. A cada uno de estos valores con nombre (un color, un tamaño de letra, un margen) se le llama **token**: en vez de escribir `#1D3557` o `16` en un control, se escribe `Color_Principal` o `Letra_Subtitulo`. El resultado:

- Cambiar la marca de una app es editar **5 valores #hex**.
- Todas las pantallas comparten letras, espacios y colores, sin revisar control por control.
- La misma pantalla funciona en laptop, tablet y celular sin duplicarla.


---

## Los 4 modelos de pantalla

Misma información, cuatro formas de navegar. Se elige según quién usa la app y cuántas secciones tiene.

Estos modelos los fui definiendo con la experiencia de construir apps para usuarios reales. En reuniones con los equipos que las usan, observé cómo navegaban, dónde se perdían y qué forma les resultaba más sencilla. Las personas que trabajan en campo, por ejemplo, prefieren pocas secciones y botones grandes, mientras que en oficina se valora ver la lista y el detalle al mismo tiempo. Cada modelo responde a una de esas necesidades.

**Son recomendaciones, no reglas.** Sirven como punto de partida, pero cada equipo y cada app tienen su propia forma de trabajar. Muchas veces la app ya existe y los usuarios están acostumbrados a ella: en ese caso no se reemplaza, se adapta. Para eso está el **modelo híbrido**, que conserva la estructura que el usuario ya conoce y le aplica el sistema (colores, letras, medidas y comportamiento responsive). Lo importante no es el modelo elegido, sino que la decisión se tome viendo cómo trabaja el usuario que va a usar la app.

| Modelo | Navegación | Cuándo lo recomiendo |
|---|---|---|
| **A · Lienzo claro** | Barra blanca arriba con píldoras | Apps de consulta y formularios simples: todo el ancho para el contenido |
| **B · Panel dual** | Menú lateral oscuro y panel de detalle a la derecha | Apps de gestión con listas largas: se ve el registro sin salir de la lista |
| **C · Pestañas píldora** | Barra oscura flotante con pestañas | Pocas secciones de uso frecuente; muy cómodo en tablet |
| **D · Catálogo** | Barra lateral flotante y tarjetas | Portales o centros de aplicaciones con muchos módulos |
| **Híbrido** | La estructura de la app original con el sistema aplicado | Modernizar una app que los usuarios ya conocen, sin cambiarles la costumbre |

| A · Lienzo claro | B · Panel dual |
|---|---|
| ![Modelo A](docs/img/modelo_A.png) | ![Modelo B](docs/img/modelo_B.png) |
| **C · Pestañas píldora** | **D · Catálogo** |
| ![Modelo C](docs/img/modelo_C.png) | ![Modelo D](docs/img/modelo_D.png) |

---

## Funciona en todos los dispositivos

No es una pantalla que se encoge: en el celular cambia la navegación, las tablas pasan a filas y los paneles de detalle se abren desde abajo.

| Celular · B | Celular · ficha | Celular · C | Celular · agenda | Celular · catálogo |
|---|---|---|---|---|
| ![](docs/img/cel_B.png) | ![](docs/img/cel_D_detalle.png) | ![](docs/img/cel_personas_C.png) | ![](docs/img/cel_calendario.png) | ![](docs/img/cel_catalogo.png) |

---

## Cómo lo definí

### 1. Cinco colores, cada uno con un rol

Elegí **5 colores** porque es el punto de equilibrio entre identidad y orden:

- **3 de marca** (principal, secundario y acento) para la jerarquía: qué es navegación, qué es selección y qué es un dato que llama la atención.
- **2 de apoyo** para gráficos y resaltados pequeños, sin competir con la marca.

Con menos colores no hay jerarquía; con más, cada pantalla termina usando uno distinto. Se aplican con la **regla 60-30-10**: 60 % neutros (fondos y tarjetas), 30 % el principal y 10 % el acento.

```powerfx
// PALETA: lo único que se cambia al pasar de una empresa a otra
Hex_Principal  = "#1D3557";   // navegación, encabezados, botón principal (30 %)
Hex_Secundario = "#2B6CB0";   // selección en el menú, enlaces
Hex_Acento     = "#14A38B";   // barras, progreso, estados (10 %) · nunca como texto
Hex_Apoyo1     = "#8FA3D9";   // gráficos, etiquetas
Hex_Apoyo2     = "#C8A97E";   // resaltados pequeños (pestaña activa)
```

### 2. Los tonos se calculan, no se eligen

De cada color salen 10 tonos, del 50 (casi blanco) al 900 (casi negro), con `ColorFade`. Así el fondo de una fila seleccionada, el hover y el botón presionado siempre combinan, y si cambia el #hex, cambian todos.

```powerfx
Color_Principal = ColorValue(Hex_Principal);
Tono_P50  = ColorFade(Color_Principal, 0.92);   // fondo teñido, hover suave
Tono_P100 = ColorFade(Color_Principal, 0.84);   // fila seleccionada, chips
Tono_P500 = Color_Principal;                    // color base
Tono_P700 = ColorFade(Color_Principal, -0.28);  // botón presionado
Tono_P900 = ColorFade(Color_Principal, -0.6);   // menú lateral oscuro
```

### 3. Tamaños estándar por tipo de pantalla

Estos son los valores que mejor me han funcionado en apps usadas en oficina y en campo:

- **Cuatro tipos de pantalla** según el ancho real (celular, tablet, laptop, monitor), no según el dispositivo.
- **Solo 4 o 5 tamaños de letra**, con diferencia clara entre ellos. Si hay 8 tamaños parecidos, el usuario no distingue qué es título y qué es texto.
- **Mínimo 12 puntos** en cualquier texto: por debajo, en un celular al sol no se lee.
- **Una sola fuente para toda la app**, definida en `Letra_Fuente` y usada en cada texto y botón (`Font: =Letra_Fuente`). Para cambiarla se edita una línea. Uso Lato: viene incluida en Power Apps, se lee bien en pantallas pequeñas y es algo más cálida que la fuente por defecto. Si la marca tiene una fuente corporativa que Power Apps no ofrece, elijo la más parecida de las disponibles.
- **Márgenes y alturas fijas por rol**: todos los botones y campos miden lo mismo, y el margen de la pantalla se reduce a la mitad en el celular.

```powerfx
Pantalla_Tipo = If(App.Width < 600, "Celular", App.Width < 900, "Tablet", App.Width < 1200, "Laptop", "Monitor");
Pantalla_EsCelular = Pantalla_Tipo = "Celular";

Letra_Hero      = Switch(Pantalla_Tipo, "Monitor", 30, "Laptop", 28, 22);   // título de la pantalla
Letra_Subtitulo = Switch(Pantalla_Tipo, "Celular", 15, 16);                 // títulos de sección
Letra_Texto     = Switch(Pantalla_Tipo, "Monitor", 14, 13);                 // contenido
Letra_Ayuda     = 12;                                                       // etiquetas, nunca menos
Letra_Fuente    = Font.Lato;                                                // una sola fuente para toda la app

Margen_Pantalla = If(Pantalla_EsCelular, 14, 28);
Alto_Control    = 44;                                // botones y campos, en todas las pantallas
Redondeo_Tarjeta = If(Estilo_EsAmable, 28, 18);      // estilo "Institucional" o "Amable"
```

La lista completa de tokens (colores, letras, medidas, estados y usuario) y cómo se usa cada grupo está en [docs/tokens.md](docs/tokens.md).

---

## Decisiones técnicas

| Decisión | Por qué |
|---|---|
| **Fórmulas con nombre** (`App.Formulas`) en vez de variables en `OnStart` | Se calculan cuando se necesitan, no retrasan la apertura de la app y siempre están actualizadas. Si cambia el ancho de la pantalla, las letras se recalculan solas |
| **Contenedores AutoLayout** en vez de posiciones X e Y | Los controles se acomodan solos al ancho disponible. Es lo que permite usar la misma pantalla en el celular |
| **Controles modernos** (basados en Fluent 2, el sistema de diseño de Microsoft que usan Teams y Office) | Aspecto actual y coherente con Microsoft 365, accesibilidad incluida (lectura por voz y teclado) y menos propiedades de estilo que mantener |
| **Nombres que se entienden** | `Color_TextoSecundario`, `Margen_Pantalla`, `Galeria_Clientes`. Otro desarrollador entiende la app sin documentación |

---

## Cómo aplicarlo en una app

1. En **Configuración > Pantalla**, desactiva "Ajustar a la pantalla", para que la app conozca el ancho real del dispositivo.
2. En la **Vista de árbol** selecciona **App**; en la lista de propiedades elige **Formulas** y pega ahí el bloque de tokens. Luego cambia solo los 5 códigos de color (`Hex_Principal` … `Hex_Apoyo2`) por los de la empresa.
3. Elige el modelo de pantalla según el tipo de app (tabla de arriba).
4. Arma cada pantalla con contenedores AutoLayout: un contenedor por zona (navegación, encabezado, contenido) y dentro de cada uno los controles.
5. En cada control usa solo tokens: `Color_Texto`, `Letra_Texto`, `Alto_Control`. Ningún valor escrito a mano.

---

## Buenas prácticas que recomiendo

**Diseño**
- Contraste mínimo de **4.5 a 1** en todo texto. Por ejemplo, un turquesa claro no se usa como texto sobre blanco; para eso está su tono 700.
- **Hover translúcido**, nunca un color sólido que tape el texto de la fila.
- **Panel de detalle solo cuando hay algo seleccionado**, con un botón para cerrarlo.
- En el celular, la **navegación va dentro del diseño**, no flotando encima del contenido: si flota, tapa el último elemento de la lista.

**Controles**
- **Un solo control donde basta uno.** El avatar es un `ModernAvatar` con iniciales, no un círculo con un texto encima.
- **El alto de un encabezado es la suma de sus textos**, para que no se corte cuando el título ocupa dos líneas.
- **Botones centrados en las galerías** con `Y = (Parent.TemplateHeight - Self.Height) / 2`.

**Lógica**
- **Permisos validados contra el registro del propio usuario**: `LookUp(Usuarios, Correo = User().Email)` y luego su rol. Nunca "si existe algún administrador en la lista".
- **La lógica que se repite va en un solo lugar**: una función propia en `App.Formulas` (ver la sección siguiente). En apps antiguas donde aún no se pueden usar, un botón oculto que se ejecuta con `Select()`.
- **Los nombres de control son únicos en toda la app**: un sufijo por pantalla (`_Lis`, `_Det`) evita errores al copiar pantallas.

---

## Novedades de Power Fx que recomiendo

Durante años, cosas simples como pedir una confirmación o reutilizar una fórmula obligaban a crear controles extra en cada pantalla. Estas novedades eliminan ese trabajo, y las aplico siguiendo la misma idea del sistema: **menos controles, la lógica en un solo lugar**.

### Confirmaciones con `Confirm()`, sin armar ventanas

Antes, para preguntar "¿Seguro que quieres eliminar este registro?" había que construir un contenedor con un fondo oscuro, un título, un mensaje y dos botones, y controlar con variables cuándo se mostraba. Luego repetirlo en cada pantalla que lo necesitara, o adaptarlo para cada acción distinta. Era mucho trabajo para algo tan común.

Ahora basta una línea en el botón: la función muestra la ventana y devuelve verdadero si el usuario confirma.

```powerfx
// Botón "Eliminar" de la fila de un contacto: sin contenedores ni variables extra
If(
    Confirm(
        "¿Eliminar a " & ThisItem.Nombre & " de la cuenta? Sus visitas se conservan.",
        {Title: "Eliminar contacto"}
    ),
    Remove(Contactos_Cuenta, ThisItem);
    Notify("Contacto eliminado de la cuenta", NotificationType.Success)
)
```

Recomiendo `Confirm()` para todas las confirmaciones simples (eliminar, salir sin guardar, cerrar un registro). Una ventana propia queda solo para cuando hay que pedir un dato adicional, como el motivo de una anulación. Requiere tener activados los controles modernos y, en apps canvas, todavía está en versión preliminar: conviene probarla en el entorno antes de llevarla a producción.

### Funciones propias en `App.Formulas`

Las **funciones definidas por el usuario** (UDF) permiten escribir una fórmula una vez y llamarla desde cualquier control, con parámetros. Reemplazan la lógica copiada en varios controles y el truco del botón oculto con `Select()`.

```powerfx
// Color de un estado: una sola definición para etiquetas, gráficos y semáforos
Color_Estado(estado: Text): Color =
    Switch(estado, "Ganada", Color_Exito, "Perdida", Color_Error, "En propuesta", Color_Info, Color_Neutro);

// Función con acciones (lleva llaves): limpiar un formulario desde cualquier botón
Limpiar_Formulario(): Void = {
    Set(varRegistro, Blank());
    Set(varModo, "Nuevo");
    Notify("Formulario listo para un registro nuevo", NotificationType.Information)
};
```

En un control se usa como cualquier función: `Fill: =Color_Estado(ThisItem.Estado)` o `OnSelect: =Limpiar_Formulario()`.

### Copiar el tema entre apps

Los **temas de los controles modernos** (colores, tipografía y estilos) ahora se pueden copiar de una app y pegar en otra. Complementa este sistema: los tokens de `App.Formulas` controlan los colores de mis contenedores y estados, y el tema copiado mantiene los controles modernos con la misma marca en todas las apps de un cliente.

### En camino: menos controles para tarjetas

Microsoft está sumando controles que reemplazan composiciones de varios controles, como un control **Card** que arma una tarjeta completa (título, contenido y acciones) en uno solo. Mientras estén en versión preliminar, sigo armando las tarjetas con contenedores; cuando estén disponibles para producción, los incorporaré al sistema.

---

## Más pantallas

| Ficha en estilo híbrido | Agenda mensual |
|---|---|
| ![](docs/img/hibrido_detalle.png) | ![](docs/img/calendario_mes.png) |

**Centro de aplicaciones (D)**

![Centro de aplicaciones del modelo D](docs/img/catalogo_D.png)

---

## Contenido del repositorio

| Carpeta | Qué contiene |
|---|---|
| [`docs/tokens.md`](docs/tokens.md) | Todos los grupos de tokens y cómo se usan |
| [`docs/img/`](docs/img/) | Capturas de las pantallas en Power Apps |

La **demo interactiva** (para cambiar paleta, modelo y dispositivo), las **plantillas de pantallas** y el bloque completo de **`App.Formulas`** los comparto con gusto si te sirven para un proyecto o una entrevista técnica. Escríbeme por [LinkedIn](https://www.linkedin.com/in/jeannolasco).

---

## Stack

Power Apps (canvas) · PowerFx · Fórmulas con nombre (`App.Formulas`) · Contenedores AutoLayout · Controles modernos (Fluent 2)

---


## Autor

**Jean Pierre Nolasco Quispe**: Power Platform & BI Developer
[LinkedIn](https://www.linkedin.com/in/jeannolasco) · [Perfil de GitHub](https://github.com/jeannolasco)

*Todas las capturas usan datos ficticios. No contiene información de ningún cliente.*
