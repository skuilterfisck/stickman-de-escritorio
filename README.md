# Mi Stickman

Un stickman que vive en tu escritorio: camina, trepa por tus ventanas, charla con vos y puede ver lo que hacés para comentarlo. Para **Windows**.

## Descargar

1. Entrá a **[Releases](../../releases)** y bajá el archivo `Instalar_MiStickman.exe` de la versión más nueva.
2. Abrilo. Se instala solo, sin pedir permisos de administrador.

> **Si Windows dice "Windows protegió tu PC":** es porque el instalador no está firmado. Tocá **Más información** → **Ejecutar de todos modos**.

## Para que charle y entienda (opcional pero recomendado)

El stickman funciona solo, pero para **hablar** con vos y **ver lo que hacés** necesita Ollama, un programa gratis que corre la inteligencia artificial en tu compu (sin internet y sin cuentas).

1. Instalá **Ollama** desde <https://ollama.com> (la versión tiene que ser **0.12.7 o más nueva**).
2. Abrí una ventana de **PowerShell** (botón Inicio → escribí `powershell`) y pegá estos dos comandos, uno por vez:

   ```
   ollama pull llama3.2:3b
   ollama pull qwen3-vl:2b
   ```

   - `llama3.2:3b` es para charlar.
   - `qwen3-vl:2b` es para que mire la pantalla y comente lo que hacés.
3. Dejá Ollama abierto (aparece cerca del reloj) y abrí el stickman.

Los modelos pesan unos GB, así que la primera descarga tarda un rato.

## Cómo se usa

- Al abrirlo aparece una ventana para **insertar** tu stickman: elegí el nombre, el color y los accesorios.
- **Clic derecho** sobre el stickman: menú con todo lo que puede hacer (hablarle, abrir o cerrar el escenario, cambiar el modo, etc.).
- Podés escribirle preguntas. Si le preguntás por un tema, busca la respuesta en **Wikipedia**.
- Si abrís el **escenario**, camina por los pisos y trepa por las paredes del dibujo.
- Tiene varios modos, de tranquilo a travieso. Elegí el que quieras desde el menú.
- Hay personajes secretos. Probá nombres y colores.

## Privacidad

- Todo corre **en tu compu**: no manda nada a internet, salvo las búsquedas a Wikipedia o a YouTube cuando se lo pedís.
- Lo de "ver lo que hacés" lo podés apagar, y hay una lista de programas que nunca mira.

## Desinstalar

Configuración de Windows → **Aplicaciones** → **Mi Stickman** → Desinstalar.

## Problemas

- **No contesta nada:** revisá que Ollama esté abierto y que bajaste los dos modelos.
- **No comenta lo que hago:** actualizá Ollama (hace falta la 0.12.7 o más) y bajá `qwen3-vl:2b`.
- Cualquier otra cosa: abrí un **Issue** en esta página y adjuntá una captura.

---

Hecho por **Skuilterfisck**. Los dibujos del escenario son propios.
