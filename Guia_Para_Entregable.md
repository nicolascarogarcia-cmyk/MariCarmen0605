# Guía Paso a Paso para tu Entregable de Git 🚀

Has creado un **Gestor de Tareas** funcional con la ayuda de la IA. ¡El código ya está listo y comentado!
Ahora es el momento de demostrar tu dominio de **Git** desde la línea de comandos, que es el objetivo principal de tu tarea.

Sigue estos pasos cuidadosamente y **no olvides tomar capturas de pantalla de tu terminal** en cada paso, ya que las necesitarás para la presentación que tienes que entregar.

---

## Fase 2: Integración de Git mediante línea de comandos

Abre la terminal integrada en tu editor de código (como VS Code) asegurándote de estar en la carpeta del proyecto (`c:\Users\Usuario\Desktop\MariCarmen0605`).

### Paso 1: Inicialización y Primer Commit

1. **Inicializa el repositorio local:**
   ```bash
   git init
   ```
   *(Toma captura de pantalla de la respuesta que dice "Initialized empty Git repository...")*

2. **Revisa el estado de los archivos (opcional pero recomendado):**
   ```bash
   git status
   ```

3. **Añade los archivos al área de preparación (staging):**
   ```bash
   git add .
   ```

4. **Revisa el estado de nuevo para ver los archivos en verde:**
   ```bash
   git status
   ```
   *(Toma captura de pantalla del área de preparación)*

5. **Haz el commit inicial:**
   ```bash
   git commit -m "Commit inicial: Base del Gestor de Tareas"
   ```
   *(Toma captura de pantalla de la creación del commit)*

---

### Paso 2: Creación de Rama y Modificación del Código

Vamos a implementar una nueva funcionalidad simulando un ciclo de desarrollo real: un botón para borrar todas las tareas completadas a la vez.

1. **Crea y muévete a una nueva rama:**
   ```bash
   git checkout -b feature-update
   ```
   *(Toma captura de pantalla)*

2. **Modifica el código (Añadir la nueva función):**
   
   Abre el archivo `index.html` y alrededor de la línea 32, busca el `div` con la clase `stats`:
   ```html
   <div class="stats">
       <span id="taskCount">0 tareas pendientes</span>
       <!-- BORRA ESTE COMENTARIO Y AÑADE LA SIGUIENTE LÍNEA: -->
       <button id="clearCompletedBtn" class="clear-btn">Limpiar completadas</button>
   </div>
   ```

   Abre el archivo `script.js` y añade lo siguiente al final del archivo:
   ```javascript
   // Función para borrar las tareas completadas (Nueva funcionalidad)
   function clearCompleted() {
       tasks = tasks.filter(task => !task.completed);
       saveTasks();
       renderTasks();
   }

   // Añadir el evento al botón de limpiar
   document.addEventListener('DOMContentLoaded', () => {
       const clearBtn = document.getElementById('clearCompletedBtn');
       if (clearBtn) {
           clearBtn.addEventListener('click', clearCompleted);
       }
   });
   ```

3. **Guarda los archivos, añádelos a Git y haz el commit en esta rama:**
   ```bash
   git status
   git add .
   git commit -m "Añade botón y función para limpiar tareas completadas"
   ```
   *(Toma capturas de pantalla de la modificación y el commit)*

---

### Paso 3: Fusión (Merge) de la Rama

Ahora que la funcionalidad está lista en la rama `feature-update`, vamos a fusionarla en la rama `main` (o `master`).

1. **Vuelve a la rama principal:**
   ```bash
   git checkout main
   ```
   *(Nota: si tu rama inicial se llama 'master' en lugar de 'main', usa `git checkout master`)*

2. **Fusiona la rama `feature-update` en tu rama principal:**
   ```bash
   git merge feature-update
   ```
   *(Toma captura de pantalla del mensaje de Fast-forward o merge)*

3. **(Opcional) Puedes borrar la rama una vez fusionada:**
   ```bash
   git branch -d feature-update
   ```

---

### Paso 4: Repositorio Remoto y GitHub Pages

1. Ve a [GitHub](https://github.com/) e inicia sesión.
2. Crea un **Nuevo Repositorio** (New Repository). 
   - Ponle un nombre como `gestor-tareas`.
   - Asegúrate de que sea **Público**.
   - **NO** añadas un archivo README, .gitignore o licencia (déjalo completamente vacío para que no haya conflictos).
3. Una vez creado, GitHub te dará unas instrucciones. Copia los comandos de la sección "push an existing repository from the command line", que serán algo así:

   ```bash
   git remote add origin https://github.com/TU_USUARIO/gestor-tareas.git
   git branch -M main
   git push -u origin main
   ```
   Ejecuta estos comandos en tu terminal.
   *(Toma captura de pantalla de la subida)*

4. **Activar GitHub Pages:**
   - En tu repositorio de GitHub, ve a la pestaña **Settings** (Configuración).
   - En la barra lateral izquierda, haz clic en **Pages**.
   - En "Source", selecciona **Deploy from a branch**.
   - Bajo "Branch", selecciona **main** y la carpeta **/root**.
   - Haz clic en **Save** (Guardar).
   - Espera un par de minutos, refresca la página, y te aparecerá el enlace activo a tu web (e.g. `https://tu_usuario.github.io/gestor-tareas/`).

---

### Entregables Finales

¡Ya tienes todo! Ahora solo te falta montar el trabajo:
1. Asegúrate de que en GitHub esté tu repositorio con el código y el `README.md`.
2. Incluye el enlace a tu GitHub Pages (puedes ponerlo en la descripción del repo o enviarlo en tu entrega).
3. Monta tu **Presentación en PDF o PowerPoint** pegando todas las capturas de pantalla que has ido tomando, documentando así el proceso que has seguido paso a paso.
