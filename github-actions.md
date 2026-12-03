# GitHub Actions

## ¿Qué es GitHub Actions?

GitHub Actions es el servicio de automatización integrado en GitHub. Ejecuta flujos de trabajo (workflows) cuando ocurre un evento en el repositorio, como un push, un pull request, un tag, una ejecución manual o una programación horaria. No sustituye a Git: Git guarda el historial y Actions reacciona a él para construir, probar o publicar el proyecto.

## ¿Por qué existe?

Antes, cada persona compilaba en su máquina y se usaba un servidor de integración aparte, como Jenkins, configurado a mano y con los scripts fuera del repositorio. GitHub Actions lleva esa automatización al propio repo: el pipeline se guarda como archivo YAML junto al código, cada ejecución corre en una máquina limpia y los resultados se entregan como artifacts o releases.

## CI y CD

La integración continua (CI) consiste en que cada push o pull request descargue el código, instale dependencias, ejecute pruebas y construya el proyecto, de modo que un error se detecte de inmediato. La entrega o despliegue continuo (CD) toma ese resultado y lo publica donde corresponde, por ejemplo como imagen Docker, como apk en un release o en un servidor web.

## ¿Qué es YAML?

YAML es un formato de texto para escribir configuración de forma legible. Sus archivos terminan en .yml o .yaml y en los apuntes aparece en los workflows de Actions, en docker-compose.yml y en pubspec.yaml. Sus reglas básicas son:

- Se escribe como clave: valor, por ejemplo name: CI básico.
- La sangría con espacios indica qué está dentro de qué; no se usan tabuladores.
- Un guion (-) marca cada elemento de una lista.
- El símbolo # inicia un comentario.
- Las expresiones ${{ ... }} no son de YAML, sino de GitHub Actions, y sirven para usar valores como el commit o un secreto.

## Dónde van los archivos

GitHub solo busca workflows en la carpeta .github/workflows/ en la raíz del repositorio. Ahí se versionan los YAML y los scripts que usan; los binarios generados y los datos sensibles no se suben al repo.

## Elementos que componen un workflow

| Elemento | Descripción |
|----------|-------------|
| **.github/workflows/*.yml** | El archivo donde se escribe qué se va a automatizar y cuándo. |
| **name:** | El nombre que se ve en la pestaña Actions. |
| **env:** | Guarda valores (variables) que se pueden usar en el workflow. |
| **on:** | Lo que hace que el workflow se ejecute. |
| **push:** | Se ejecuta cuando se suben cambios a una rama. |
| **pull_request:** | Se ejecuta cuando alguien abre un pull request. |
| **tags: [ 'v*' ]** | Se ejecuta cuando se crea una versión, como v1.0. |
| **workflow_dispatch:** | Se ejecuta al presionar un botón en GitHub. |
| **schedule:** | Se ejecuta en un horario fijo, por ejemplo cada lunes. |
| **jobs:** | Las tareas que se van a hacer. Si hay varias, se hacen al mismo tiempo. |
| **needs:** | Hace que una tarea espere a que termine otra. |
| **if:** | Hace que una tarea o un paso solo se ejecute si se cumple una condición. |
| **strategy.matrix:** | Repite una tarea con distintas versiones o configuraciones. |
| **runs-on:** | La computadora donde se ejecuta la tarea. Al terminar, se borra. |
| **ubuntu-latest** | Computadora con Linux. |
| **windows-latest** | Computadora con Windows. |
| **macos-latest** | Computadora con Mac. |
| **self-hosted** | Una computadora propia. |
| **steps:** | Los pasos de la tarea, en orden. |
| **run:** | Ejecuta un comando. |
| **uses:** | Usa una acción ya hecha por alguien más. |
| **with:** | Le da datos a la acción que se usa con uses. |
| **actions/checkout@v4** | Descarga el código del repositorio para poder trabajar con él. |
| **actions/upload-artifact@v4** | Guarda un archivo generado (como un apk) para descargarlo después. |
| **${{ secrets.NOMBRE }}** | Usa un dato privado, como una contraseña, sin mostrarlo. |
| **actions/cache@v4** | Guarda cosas ya descargadas para que la siguiente vez sea más rápido. |
| **environment:** | Indica si se publica en pruebas o en producción. |
