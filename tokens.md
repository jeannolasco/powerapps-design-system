# Tokens del sistema de diseño

Todos los valores visuales de la app viven en **`App.Formulas`** como fórmulas con nombre. Los controles nunca llevan un color o un tamaño escrito a mano: usan estos nombres.

Requisito: en Configuración > Pantalla, la opción **"Ajustar a la pantalla" desactivada**, para que `App.Width` cambie con el dispositivo.

---

## Grupos de tokens

| Grupo | Ejemplos | Para qué |
|---|---|---|
| **Paleta** | `Hex_Principal`, `Hex_Secundario`, `Hex_Acento`, `Hex_Apoyo1`, `Hex_Apoyo2` | Los 5 colores del cliente. Es lo único que se edita al cambiar de marca |
| **Tonos** | `Tono_P50` … `Tono_P900`, `Tono_A700`, `Tono_X2_100` | Variaciones claras y oscuras calculadas con `ColorFade` |
| **Neutros** | `Color_FondoApp`, `Color_Superficie`, `Color_Texto`, `Color_TextoSecundario`, `Color_Borde` | El 60 % de la pantalla: fondos, tarjetas y texto |
| **Sobre oscuro** | `Color_TextoSobreOscuro`, `Color_SobreOscuro`, `Color_HoverOscuro` | Texto y botones encima del menú o la tarjeta protagonista |
| **Estados** | `Color_Exito`, `Color_Alerta`, `Color_Error`, `Color_Info` y sus fondos | Mensajes y etiquetas de estado, siempre en pareja texto y fondo |
| **Interacción** | `Color_Hover`, `Color_Presionado` | Transparencias del principal que dejan ver el texto debajo |
| **Pantalla** | `Pantalla_Tipo`, `Pantalla_EsCelular`, `Pantalla_EsAncha` | Deciden la navegación, las columnas y los paneles |
| **Letras** | `Letra_Hero`, `Letra_Indicador`, `Letra_Subtitulo`, `Letra_Texto`, `Letra_Ayuda` | 4 o 5 tamaños con contraste fuerte, mínimo 12 |
| **Medidas** | `Margen_Pantalla`, `Espacio_Normal`, `Alto_Control`, `Ancho_Lateral`, `Redondeo_Tarjeta` | Espacios, alturas y radios coherentes en toda la app |
| **Estilo** | `Estilo_Activo` (`"Institucional"` o `"Amable"`) | Cambia los radios de tarjetas y elementos con un solo valor |
| **Usuario** | `Usuario_Nombre`, `Usuario_Rol`, `Usuario_EsAdmin` | Permisos calculados una vez y reutilizados en todas las pantallas |
| **Mensajes** | `Mensaje_SinAcceso`, `Mensaje_Guardado` | Textos repetidos escritos en un solo lugar |

---

## Escala de tonos

| Tono | Uso |
|---|---|
| 50 | Fondo teñido, hover suave |
| 100 | Chips, ícono destacado, fila seleccionada |
| 200 | Borde de selección, pista de barras de progreso |
| 300 – 400 | Gráficos |
| **500** | **Color base**: cabecera, botón principal |
| 600 | Hover del botón |
| 700 | Presionado y texto sobre tono 100. En el acento, es el tono para texto o botón con letras blancas |
| 800 – 900 | Tarjeta protagonista y menú lateral oscuro |

```powerfx
// ColorFade con valor positivo aclara hacia el blanco; con valor negativo oscurece hacia el negro
Tono_A100 = ColorFade(Color_Acento, 0.84);   // fondo de la etiqueta "Completado"
Tono_A700 = ColorFade(Color_Acento, -0.28);  // texto turquesa legible sobre blanco
```

---

## Ejemplo de uso en un control

```yaml
- Texto_Titulo:
    Control: ModernText@1.0.0
    Properties:
      Text: ="Cuentas"
      Size: =Letra_Hero
      Color: =Color_Texto
      Font: =Letra_Fuente
      Width: =Parent.Width
```

```yaml
- Panel_Proyectos:
    Control: GroupContainer@1.5.0
    Variant: AutoLayout
    Properties:
      Fill: =Color_Panel
      LayoutDirection: =LayoutDirection.Vertical
      Width: =If(Pantalla_EsCelular, Parent.Width, Pantalla_Tipo = "Tablet", 360, 440)
```

---

## Responsive: qué cambia por dispositivo

| | Celular (< 600) | Tablet (600 – 899) | Laptop y monitor (≥ 900) |
|---|---|---|---|
| Navegación | Barra inferior o superior compacta | Menú solo con íconos | Menú completo con textos |
| Tablas | Filas con nombre y detalle | Se ocultan columnas secundarias | Todas las columnas |
| Panel de detalle | Hoja que sube desde abajo | Panel superpuesto | Panel fijo a la derecha |
| Indicadores | 2 o 3 por fila | 2 por fila | 4 por fila |
