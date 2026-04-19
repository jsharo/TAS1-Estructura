# Informe de Práctica: Comandos de Linux y Manipulación de Archivos

**2. Tiempo de duración:** 1 Hora

**3. Fundamentos:**

El sistema operativo Linux se basa en una estructura de archivos jerárquica que comienza desde el directorio raíz (`/`). A diferencia de otros sistemas, en Linux "todo es un archivo", lo que permite una manipulación potente a través de la interfaz de línea de comandos (CLI). La terminal actúa como un intérprete entre el usuario y el kernel del sistema.



Los comandos básicos de navegación como `ls`, `cd` y `pwd` permiten al usuario desplazarse por el árbol de directorios de manera eficiente. La creación de archivos mediante `touch` o `echo` y la organización con `mkdir` son tareas cotidianas para un administrador de sistemas o desarrollador. Uno de los conceptos más potentes es el **Redireccionamiento de entrada/salida**. 



El operador `>` permite enviar la salida de un comando a un archivo (sobrescribiendo), mientras que `>>` añade contenido al final del archivo. Las "tuberías" o *pipes* (`|`) permiten conectar la salida de un comando directamente con la entrada de otro, creando flujos de trabajo complejos a partir de herramientas simples. Entender estos fundamentos es vital para la automatización y la gestión de servidores web modernos, donde la interfaz gráfica suele ser inexistente.

**4. Conocimientos previos:**
* Conceptos básicos de sistemas operativos.
* Instalación de WSL o manejo de terminal en Mac/Linux.
* Manejo básico de un navegador web para GitHub.

**5. Objetivos a alcanzar:**
* Gestionar directorios y subdirectorios desde la CLI.
* Aplicar comandos de creación, copia, movimiento y eliminación de archivos.
* Utilizar operadores de redirección para gestionar el contenido de archivos de texto.
* Generar reportes de actividad mediante el comando `history`.

**6. Equipo necesario:**
* Computadora con sistema operativo Windows (WSL2/GitBash) o Linux/Mac.
* Terminal Warp instalada.
* Cuenta activa en GitHub.

**7. Material de apoyo:**
* [Guía rápida de comandos Linux](https://github.com/maguaman2/informe-tendencias)
* Video de clase sobre comando bàsico de Linux

**8. Procedimiento:**

**Paso 1:** Creación del directorio raíz del proyecto y sus subcarpetas.
`mkdir proyecto_comandos && cd proyecto_comandos && mkdir documentos imagenes scripts`

**Paso 2:** Creación y edición de contenido en `notas.txt` usando redireccionamiento.
`echo "Línea 1..." > documentos/notas.txt`

**Paso 3:** Gestión de respaldos mediante `cp` (copiar) y `mv` (mover).

**Paso 4:** Aplicación de concatenación de archivos.
`cat documentos/notas.txt > documentos/resumen.txt`

**Paso 5:** Limpieza del entorno de trabajo con `rm` y `rmdir`.

**9. Resultados esperados:**
* Una estructura de carpetas organizada.
* Archivos con contenido generado dinámicamente desde la terminal.
* Un archivo de historial que documente todos los pasos realizados correctamente.

**10. Bibliografía:**
* Stallings, W. (2017). *Operating Systems: Internals and Design Principles*. Pearson.
* Shotts, W. (2019). *The Linux Command Line: A Complete Introduction*. No Starch Press.
