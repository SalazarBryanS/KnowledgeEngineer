# Comandos de Git

Este documento describe los comandos de Git más utilizados durante el desarrollo del proyecto, explicando su función, sintaxis, parámetros, banderas y las variantes de uso más comunes.

---

# git status

## ¿Qué hace?

Muestra el estado actual del repositorio, indicando la rama activa, los archivos modificados, los archivos preparados para el próximo commit (Staging Area) y los archivos que aún no están siendo rastreados por Git.

## Sintaxis

```bash
git status
```

## Parámetros

Este comando no requiere parámetros.

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `-s` | `--short` | Muestra una versión resumida del estado del repositorio. |
| `-b` | `--branch` | Muestra información adicional de la rama actual. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git status` | Muestra el estado completo del repositorio. |
| `git status -s` | Muestra una versión resumida. |
| `git status -sb` | Muestra la rama actual y un resumen de los cambios. |

---

# git add

## ¿Qué hace?

Agrega archivos al Staging Area para que puedan incluirse en el próximo commit.

## Sintaxis

```bash
git add <archivo>
```

## Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| `<archivo>` | Archivo que será agregado al Staging Area. |

## Banderas

Este comando no posee banderas importantes para el uso diario.

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git add .` | Agrega todos los archivos modificados del directorio actual. |
| `git add archivo.txt` | Agrega únicamente un archivo específico. |
| `git add carpeta/` | Agrega todos los archivos de una carpeta. |
| `git add *.py` | Agrega todos los archivos con extensión `.py`. |

---

# git commit

## ¿Qué hace?

Guarda los cambios almacenados en el Staging Area creando una nueva versión del proyecto.

## Sintaxis

```bash
git commit -m "Mensaje"
```

## Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| `"Mensaje"` | Describe los cambios realizados en el commit. |

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `-m` | `--message` | Permite escribir el mensaje del commit directamente desde la terminal. |
| `-a` | `--all` | Incluye automáticamente todos los archivos modificados que ya están siendo rastreados por Git. No incluye archivos nuevos. |
| `--amend` | Amend | Modifica el último commit, permitiendo cambiar el mensaje o agregar cambios olvidados. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git commit -m "mensaje"` | Crea un commit con un mensaje. |
| `git commit` | Abre el editor para escribir el mensaje. |
| `git commit -am "mensaje"` | Agrega automáticamente archivos modificados y crea el commit. |
| `git commit --amend` | Modifica el último commit realizado. |

---

# git push

## ¿Qué hace?

Envía los commits almacenados en el repositorio local hacia un repositorio remoto.

## Sintaxis

```bash
git push
```

## Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| `origin` | Nombre del repositorio remoto. |
| `rama` | Rama que será enviada al repositorio remoto. |

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `-u` | `--set-upstream` | Asocia una rama local con una rama remota para futuros Push y Pull. |
| `--force` | Force | Fuerza el envío de cambios sobrescribiendo el historial remoto. Debe utilizarse con mucho cuidado. |
| `--tags` | Tags | Envía todas las etiquetas (tags) al repositorio remoto. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git push` | Envía la rama actual al repositorio remoto asociado. |
| `git push origin develop` | Envía la rama Develop al remoto Origin. |
| `git push -u origin feature/docs` | Crea la rama remota y la asocia con la rama local. |
| `git push --force` | Fuerza el Push sobrescribiendo el historial remoto. |

---

# git pull

## ¿Qué hace?

Descarga los cambios del repositorio remoto y los integra automáticamente en la rama actual.

Internamente ejecuta:

```text
git fetch
+
git merge
```

## Sintaxis

```bash
git pull
```

## Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| `origin` | Nombre del repositorio remoto. |
| `rama` | Rama remota que será descargada. |

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `--rebase` | Rebase | Descarga los cambios remotos y aplica los commits locales sobre ellos en lugar de realizar un Merge. Produce un historial más limpio. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git pull` | Actualiza la rama actual utilizando el remoto asociado. |
| `git pull origin develop` | Descarga los cambios de `origin/develop`. |
| `git pull --rebase` | Actualiza la rama utilizando Rebase. |

---

# git fetch

## ¿Qué hace?

Descarga los cambios del repositorio remoto sin integrarlos automáticamente en la rama actual.

## Sintaxis

```bash
git fetch
```

## Parámetros

No requiere parámetros.

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `--all` | All | Descarga los cambios de todos los repositorios remotos configurados. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git fetch` | Descarga los cambios del remoto asociado. |
| `git fetch origin` | Descarga únicamente los cambios del remoto Origin. |
| `git fetch --all` | Descarga los cambios de todos los remotos. |

---

# git branch

## ¿Qué hace?

Permite listar, crear y eliminar ramas.

## Sintaxis

```bash
git branch
```

## Parámetros

No requiere parámetros.

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `-a` | `--all` | Muestra ramas locales y remotas. |
| `-r` | `--remotes` | Muestra únicamente ramas remotas. |
| `-d` | `--delete` | Elimina una rama local que ya fue fusionada. |
| `-D` | Delete Force | Fuerza la eliminación de una rama local. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git branch` | Lista las ramas locales. |
| `git branch nueva-rama` | Crea una nueva rama. |
| `git branch -a` | Lista ramas locales y remotas. |
| `git branch -r` | Lista únicamente ramas remotas. |
| `git branch -d feature/docs` | Elimina una rama local. |
| `git branch -D feature/docs` | Fuerza la eliminación de una rama local. |

---

# git checkout

## ¿Qué hace?

Permite cambiar de rama o crear una nueva rama y cambiar automáticamente hacia ella.

## Sintaxis

```bash
git checkout <rama>
```

## Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| `rama` | Rama a la que se desea cambiar. |

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `-b` | Branch | Crea una nueva rama y cambia inmediatamente a ella. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git checkout develop` | Cambia a la rama Develop. |
| `git checkout main` | Cambia a la rama Main. |
| `git checkout -b feature/login` | Crea una nueva rama y cambia a ella. |

---

# git merge

## ¿Qué hace?

Fusiona los cambios de una rama dentro de la rama actual.

## Sintaxis

```bash
git merge <rama>
```

## Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| `rama` | Rama cuyos cambios serán integrados. |

## Banderas

No posee banderas importantes para este proyecto.

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git merge feature/docs` | Fusiona la rama Feature con la rama actual. |
| `git merge develop` | Fusiona la rama Develop con la rama actual. |

---

# git log

## ¿Qué hace?

Muestra el historial de commits del repositorio.

## Sintaxis

```bash
git log
```

## Parámetros

No requiere parámetros.

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `--oneline` | Oneline | Muestra un resumen de cada commit en una sola línea. |
| `--graph` | Graph | Dibuja el árbol de ramas y merges. |
| `--all` | All | Incluye los commits de todas las ramas. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git log` | Historial completo de commits. |
| `git log --oneline` | Historial resumido. |
| `git log --graph --oneline --all` | Historial gráfico de todas las ramas. |

---

# git remote

## ¿Qué hace?

Permite administrar los repositorios remotos asociados al proyecto.

## Sintaxis

```bash
git remote
```

## Parámetros

No requiere parámetros.

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `-v` | Verbose | Muestra el nombre y la URL de cada repositorio remoto. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git remote` | Lista los remotos configurados. |
| `git remote -v` | Muestra el nombre y la URL de cada remoto. |
| `git remote add origin <url>` | Agrega un nuevo repositorio remoto. |
| `git remote remove origin` | Elimina un repositorio remoto. |

---

# git diff

## ¿Qué hace?

Muestra las diferencias entre versiones de los archivos.

## Sintaxis

```bash
git diff
```

## Parámetros

No requiere parámetros.

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `--staged` | Staged | Compara los archivos que ya fueron agregados al Staging Area. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git diff` | Muestra cambios aún no agregados al Staging Area. |
| `git diff --staged` | Muestra cambios preparados para el próximo commit. |

---

# git restore

## ¿Qué hace?

Permite restaurar archivos descartando cambios o eliminándolos del Staging Area.

## Sintaxis

```bash
git restore <archivo>
```

## Parámetros

| Parámetro | Descripción |
|-----------|-------------|
| `<archivo>` | Archivo que será restaurado. |

## Banderas

| Bandera | Nombre | Descripción |
|----------|--------|-------------|
| `--staged` | Staged | Quita un archivo del Staging Area sin eliminar los cambios del Working Directory. |

## Variantes más utilizadas

| Comando | Descripción |
|----------|-------------|
| `git restore archivo.txt` | Descarta los cambios realizados en un archivo. |
| `git restore --staged archivo.txt` | Elimina el archivo del Staging Area manteniendo los cambios locales. |