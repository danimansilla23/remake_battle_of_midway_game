# Battle of Midway - Proyecto Java

## Descripción
Este es un juego de Battle of Midway desarrollado en Java usando Swing.

## Requisitos
- Java JDK 8 o superior
- Visual Studio Code con Extension Pack for Java

## Cómo ejecutar el proyecto

### Opción 1: Usando VS Code
1. Abre el proyecto en VS Code
2. Presiona `Ctrl+Shift+P` y ejecuta "Java: Run Java"
3. Selecciona la clase `battelofmidway.Menu`

### Opción 2: Usando el archivo ejecutable
1. Ejecuta el archivo `ejecutar_juego.bat`

### Opción 3: Desde terminal
1. Abre una terminal en el directorio del proyecto
2. Compila: `javac -d build/classes -cp . src/battelofmidway/*.java`
3. Ejecuta: `java -cp build/classes battelofmidway.Menu`

### Opción 4: Usando tareas de VS Code
1. Presiona `Ctrl+Shift+P`
2. Ejecuta "Tasks: Run Task"
3. Selecciona "Run Battle of Midway"

## Estructura del proyecto
- `src/battelofmidway/` - Código fuente Java
- `recursos/` - Imágenes y recursos del juego
- `Sonidos/` - Archivos de audio
- `build/classes/` - Archivos compilados

## Errores corregidos
✅ Eliminados imports no utilizados  
✅ Agregadas anotaciones @Override  
✅ Convertido Runnable anónimo a lambda  
✅ Agregados modificadores final a campos  
✅ Configuración de VS Code optimizada  

## Controles del juego
- Usa las flechas izquierda/derecha para navegar en el menú
- Haz clic en "Jugar" para iniciar el juego
- Haz clic en "Configuración" para ajustar opciones
