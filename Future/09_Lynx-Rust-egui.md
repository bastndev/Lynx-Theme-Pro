# 09 · Lynx Rust para egui

El tema oscuro de VS Code está en [09_Lynx-Rust-theme.json](../src/themes/09_Lynx-Rust-theme.json). El siguiente paso es llevar su paleta al IDE en Rust. La [captura de referencia](../public/github/screenshots/themes/rust-theme.png) muestra un archivo Rust con la gramática integrada de VS Code.

## Para retomar en el IDE

> Localiza `Palette`, `Accent`, el editor y el resaltador. Integra Lynx Rust como tema oscuro seleccionable. Respeta el orden del código existente, el tema claro, el acento guardado y las medidas de los controles. Empieza por el editor y los botones. Comprueba después una selección sobre la línea activa y una notificación con acciones.

El archivo de VS Code admite comentarios JSONC. En los nueve temas coinciden las líneas de [interfaz](../src/themes/09_Lynx-Rust-theme.json#L8), [colores semánticos](../src/themes/09_Lynx-Rust-theme.json#L557), [reglas TextMate](../src/themes/09_Lynx-Rust-theme.json#L595) y [reglas de Rust](../src/themes/09_Lynx-Rust-theme.json#L1655). Para llevarlo a egui basta con mapear cada función visual del IDE al color correspondiente.

## Interfaz

| Elemento | Color | Uso |
| --- | --- | --- |
| Editor, paneles, terminal | `#141413` | `Palette::background` |
| Título y pestañas inactivas | `#10100F` | Separar la cabecera del editor |
| Menús y notificaciones | `#1F1F1D` | Borde `#3C3936` |
| Texto principal y secundario | `#FFFFFF` · `#A1A1A1` | `foreground` y `muted` |
| Acento, cursor, foco | `#FF9354` | `Accent::Orange.color(Theme::Dark)` |
| Botón principal | `#FF9354` · `#FFAC7D` al pasar el puntero | Texto e icono `#141413` |
| Controles neutros | `#FFFFFF14` · `#FFFFFF24` | Al pasar el puntero y al presionar, alfa 20 y 36 |
| Línea activa | `#FFFFFF05` | Pintar primero sobre el fondo |
| Selección activa e inactiva | `#FF935432` · `#FF935424` | Alfa 50 y 36. Conservar los colores de sintaxis |
| Información, éxito y aviso | `#0096FF` · `#22C55E` · `#FFD780` | Acompañar con icono o texto |
| Error y acción destructiva pulsada | `#FF8585` · `#FF6B6B` | Mantener `danger_colors` |
| Cierre de ventana del IDE | `#C42B1C` · `#A82518` | Icono blanco en ambos estados |

Los valores de ocho cifras siguen el orden `#RRGGBBAA`. Para `#FF935432`, el último byte `0x32` equivale a 50 de 255. Usa `from_rgba_unmultiplied_const` para pasar los canales originales a egui.

## Adaptación inicial

Este ejemplo va junto a `Palette`, con `Color32` y `Theme` en el ámbito. Ejecútalo al configurar el tema. Deja que el editor pinte la sintaxis y sus capas de selección. Se probó en un proyecto temporal con egui 0.38.1 y una versión mínima de `Palette`.

```rust
pub fn apply_rust_visuals(ctx: &egui::Context) {
    let p = Palette::for_theme(Theme::Dark);
    ctx.style_mut_of(Theme::Dark, |style| {
        let v = &mut style.visuals;
        v.panel_fill = p.background;
        v.window_fill = Color32::from_rgb(0x1F, 0x1F, 0x1D);
        v.text_edit_bg_color = Some(p.background);
        v.widgets.noninteractive.fg_stroke.color = p.foreground;
        v.weak_text_color = Some(p.muted);
        v.selection.bg_fill = Color32::from_rgba_unmultiplied_const(255, 147, 84, 50);
        v.selection.stroke.color = p.foreground;
        v.warn_fg_color = Color32::from_rgb(0xFF, 0xD7, 0x80);
        v.error_fg_color = p.danger;
    });
    ctx.request_repaint();
}
```

Al elegir el tema Rust por primera vez, usa `Accent::Orange.apply(ctx)` si no hay una preferencia guardada. Si ya existe una elección, aplica esa. El código de partida usa `Blue` como valor por defecto global y `insert_temp` para el estado de sesión. Recupera la preferencia persistente antes de llamar a `apply`.

Para un botón relleno combina `accent.color(theme)` y `accent.on_color(theme)`. El naranja oscuro del tema claro es `#AC4208` y lleva texto blanco. Mantén la información en azul aunque cambie el acento. Conserva el foco de 2 puntos con separación de 4, y el botón de 32 puntos con radio de 6.

## Resaltado de Rust

| Función | Ejemplo | Color |
| --- | --- | --- |
| Palabras clave y propagación de errores | `fn`, `impl`, `match`, `?` | `#FF9354` |
| Funciones y métodos | `from_rgb`, `apply` | `#28A5FF` |
| Tipos, estructuras y enumeraciones | `Color32`, `Accent` | `#FFF1A0` |
| Traits, macros y préstamos | `Render` en `trait Render`, `format!`, `&mut` | `#7DDCE5` |
| Atributos y variantes | `#[test]` · `Some`, `Err` | `#FFB884` · `#FFCA9F` |
| Lifetimes e interpolación | `'a`, `{value}` | `#EFA7DA` |
| Cadenas y números | `"Ember"` · `0x14` | `#35D68A` · `#DEB2FF` |
| Variables, parámetros y campos | `value`, `ctx`, `self.rgb` | `#FFFFFF` · `#ECF9FF` · `#D6E7F4` |
| Comentarios y documentación | `//` · `///` | `#A1A1A1` · `#B8B4AF` |

Si el editor combina un analizador sintáctico con tokens semánticos, usa la misma paleta para ambos. Conserva la cursiva de los lifetimes y la negrita cursiva de las macros. Comprueba que `'a` y el carácter `'a'` reciban estilos distintos.

## Comprobaciones

- Cambia entre oscuro y claro con los tres acentos. Revisa los enlaces, el foco, las insignias y el texto de los botones. Conserva la prueba `changing_accent_updates_both_themes`.
- Sobre `#FF9354`, el texto `#141413` da 8,39:1 de contraste. El blanco da 2,20:1. En el tema claro, blanco sobre `#AC4208` da 5,94:1.
- La referencia de VS Code da un mínimo de 6,95:1 en sintaxis, 4,86:1 con selección y 4,59:1 al superponer la selección a la línea activa. Repite las mediciones con la composición real del IDE y busca al menos 4,5:1 para texto.
- Prueba una notificación con una acción principal y dos secundarias, un `match` con variantes y una llamada a `format!` con interpolación. Verifica el resultado con y sin tokens semánticos.
