# Manual de usuario de GitHub: ruta de gestión de DeporPlaza

Guía para los integrantes del equipo. Regla básica: todo cambio nace de un issue, se desarrolla en una rama propia, entra por Pull Request y solo avanza si el CI está en verde.

## Ruta de gestión paso a paso

1. **Tomar la actividad en el tablero.** Abrir el proyecto “DeporPlaza – Tablero de Control”, elegir un issue del sprint y moverlo a **In Progress**. Cada cambio nace de un issue.
2. **Actualizar develop.** Partir siempre de la versión más reciente de la rama de integración.

   ```
   git switch develop
   git pull
   ```

3. **Crear la rama de trabajo.** Una rama por issue, con el número y una descripción corta.

   ```
   git switch -c feature/issue-7-ci
   ```

4. **Hacer los cambios y registrarlos.** Guardar los cambios con commits que sigan la convención: feat, fix, docs, chore o ci.

   ```
   git add .
   git commit -m "feat: descripción del cambio"
   ```

5. **Subir la rama a GitHub.** La primera vez se enlaza con el remoto; luego basta con git push.

   ```
   git push -u origin feature/issue-7-ci
   ```

6. **Abrir el Pull Request hacia develop.** En GitHub, **Compare & pull request**. Verificar que la base sea **develop**. Escribir un título claro y, en la descripción, “Closes #N” cuando el issue termine con este cambio.
7. **Esperar el CI.** Se ejecutan los checks “Validar archivos y sintaxis” y “Probar API contra MySQL”. Si alguno falla, abrir **Details**, leer el log, corregir y hacer un nuevo push a la misma rama.
8. **Fusionar en develop.** Con los dos checks en verde, pulsar **Merge pull request** y **Confirm merge**. El issue pasa a Done.
9. **Preparar la versión.** Crear la rama de release desde develop actualizado.

   ```
   git switch develop
   git pull
   git switch -c release/v1.0.0
   git push -u origin release/v1.0.0
   ```

10. **Pasar a producción.** Abrir un Pull Request de release/v1.0.0 hacia **main**, esperar el CI en verde y fusionar. Al fusionar, se ejecuta el CD (cd.yml) y se genera el paquete.
11. **Etiquetar la versión.** Crear la etiqueta anotada en main. Al subirla, release.yml publica el release.

   ```
   git switch main
   git pull
   git tag -a v1.0.0 -m "Primera versión estable"
   git push origin v1.0.0
   ```

12. **Verificar el resultado.** En **Actions**, abrir “CD - Entrega a producción” y comprobar los jobs y el artefacto deporplaza-paquete. En **Releases** (página principal del repositorio), comprobar la versión publicada.
13. **Corregir un error en producción (hotfix).** Crear la rama desde main, corregir, abrir Pull Request hacia main y también hacia develop, y publicar una nueva etiqueta (por ejemplo v1.0.1).

   ```
   git switch main
   git pull
   git switch -c hotfix/descripcion-corta
   ```

14. **Volver a una versión anterior.** Descargar el artefacto o el release de la etiqueta anterior desde GitHub, o revertir el cambio con un commit de reversión y seguir el mismo flujo.

   ```
   git revert <hash-del-commit>
   ```


## Dónde encontrar cada cosa en GitHub

| Pestaña | Qué contiene |
|---|---|
| Issues | Actividades del proyecto con su descripción y checklist. |
| Projects | Tablero de control: vistas Board, Table y Roadmap. |
| Pull requests | Cambios en revisión y resultados de los checks del CI. |
| Actions | Ejecuciones de ci.yml, ci-integracion.yml, cd.yml y release.yml, con sus logs y artefactos. |
| Releases | Versiones publicadas (v1.0.0). |
| Settings | Colaboradores, protección de ramas, secretos y variables de Actions. |

## Comandos de referencia

| Comando | Uso |
|---|---|
| `git status` | Muestra los archivos modificados y la rama actual. |
| `git switch <rama>` | Cambia de rama. |
| `git switch -c <rama>` | Crea una rama nueva y cambia a ella. |
| `git add . y git commit -m "..."` | Prepara y registra los cambios. |
| `git push -u origin <rama>` | Sube una rama nueva y la enlaza con el remoto. |
| `git pull` | Trae los cambios del remoto a la rama actual. |
| `git log --oneline --graph --all --decorate` | Muestra el historial de ramas y etiquetas. |
| `git tag -a vX.Y.Z -m "..."` | Crea una etiqueta anotada de versión. |
| `git remote -v` | Muestra a qué repositorio apunta origin. |

## Problemas frecuentes y solución

| Situación | Qué hacer |
|---|---|
| El CI falla en “Validar sintaxis de JavaScript” | Abrir el log del paso: indica el archivo y la línea del error. Probar localmente con node --check server.js. |
| El CI falla en “Verificar que no hay secretos ni dependencias versionadas” | Hay .env o node_modules en el repositorio. Ejecutar git rm -r --cached node_modules .env y subir el cambio. |
| El push se sube al repositorio equivocado | Revisar con git remote -v y corregir con git remote set-url origin <URL del repositorio>. |
| El push da error 403 o “permission denied” | Windows guardó credenciales de otra cuenta. Borrar las entradas de github.com en el Administrador de credenciales y volver a iniciar sesión. |
| El Pull Request apunta a la rama equivocada | En la pantalla del Pull Request, cambiar la base (base) a develop, o a main solo para releases. |
| El release da error 403 en Actions | En Settings > Actions > General > Workflow permissions, elegir “Read and write permissions” y volver a ejecutar el workflow. |
| El job “Desplegar en Railway” aparece omitido | Es lo esperado mientras la variable DEPLOY_ENABLED no valga true. |
