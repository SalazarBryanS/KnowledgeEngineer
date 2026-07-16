# Git - Conceptos Fundamentales

## ¿Qué es Git?

Git es un sistema de control de versiones distribuido que permite registrar, administrar y controlar los cambios realizados sobre un proyecto a lo largo del tiempo.

Su principal objetivo es facilitar el desarrollo de software, mantener un historial completo de cambios y permitir el trabajo colaborativo entre múltiples desarrolladores.

---

# ¿Qué es un Sistema de Control de Versiones?

Un Sistema de Control de Versiones (Version Control System - VCS) es una herramienta que permite registrar las diferentes versiones de un proyecto.

Gracias a un VCS es posible:

- Conocer quién realizó un cambio.
- Saber cuándo se realizó.
- Recuperar versiones anteriores.
- Trabajar simultáneamente con otros desarrolladores.
- Integrar cambios de diferentes personas.

Git es actualmente el sistema de control de versiones más utilizado en la industria.

---

# Repositorio (Repository)

Un repositorio es el lugar donde Git almacena el proyecto junto con todo su historial de cambios.

Existen dos tipos de repositorios:

- Repositorio Local
- Repositorio Remoto

---

# Repositorio Local

Es la copia del proyecto almacenada en la computadora del desarrollador.

Aquí se realizan todas las modificaciones antes de compartirlas con otros colaboradores.

---

# Repositorio Remoto

Es la copia del proyecto almacenada en un servidor.

Su objetivo es compartir el código entre los diferentes desarrolladores.

Los repositorios remotos suelen alojarse en plataformas como:

- GitHub
- GitLab
- Bitbucket

---

# GitHub

GitHub es una plataforma para alojar repositorios Git en la nube.

Es importante entender que Git y GitHub no son lo mismo.

Git es el sistema de control de versiones.

GitHub es un servicio que almacena repositorios Git.

---

# Remote

Un Remote representa una conexión hacia un repositorio remoto.

Cada Remote posee:

- Un nombre (alias).
- Una dirección URL.

Ejemplo:

origin

↓

https://github.com/usuario/proyecto.git

Un repositorio puede tener múltiples Remotes.

---

# Origin

Origin es el nombre que Git asigna por defecto al repositorio remoto principal.

No es una palabra reservada.

Podría llamarse:

- origin
- github
- empresa
- servidor

Sin embargo, la convención utilizada en prácticamente todos los proyectos es utilizar el nombre **origin**.

Ejemplo:

```bash
git push origin main
```

Significa:

Enviar la rama **main** al repositorio remoto llamado **origin**.

---

# Branch (Rama)

Una Branch representa una línea independiente de desarrollo.

Permite desarrollar nuevas funcionalidades sin afectar otras ramas del proyecto.

Ejemplo:

main

↓

develop

↓

feature/login

Cada rama posee su propio historial de commits.

---

# Main

Main representa la versión estable del proyecto.

Normalmente contiene únicamente código listo para producción.

---

# Develop

Develop representa la rama principal de desarrollo.

Las nuevas funcionalidades son integradas primero en esta rama antes de pasar a Main.

---

# Feature Branch

Una Feature Branch es una rama creada para desarrollar una única funcionalidad.

Ejemplos:

- feature/login
- feature/database
- feature/docs
- feature/api

Una vez finalizada la funcionalidad, la rama se fusiona nuevamente con Develop mediante un Merge o un Pull Request.

---

# Commit

Un Commit representa una fotografía (Snapshot) del proyecto en un momento específico.

Cada Commit almacena los cambios realizados desde el commit anterior.

Todo el historial del proyecto está compuesto por commits.

---

# Working Directory

Es el conjunto de archivos sobre los que el desarrollador está trabajando actualmente.

Aquí se realizan las modificaciones antes de agregarlas al repositorio.

---

# Staging Area

La Staging Area es un área temporal donde Git almacena los archivos seleccionados antes de crear un Commit.

Flujo:

Working Directory

↓

git add

↓

Staging Area

↓

git commit

↓

Repositorio Local

---

# HEAD

HEAD representa la referencia al commit actual sobre el cual se encuentra trabajando Git.

Generalmente apunta al último commit de la rama activa.

---

# Merge

Un Merge consiste en fusionar los cambios de una rama dentro de otra.

Ejemplo:

feature/login

↓

develop

El objetivo es integrar el trabajo realizado en una rama al historial de otra.

---

# Pull Request (PR)

Un Pull Request es una solicitud para fusionar una rama dentro de otra.

Generalmente se crea desde GitHub.

Antes de aceptar un Pull Request es posible:

- Revisar el código.
- Agregar comentarios.
- Solicitar cambios.
- Aprobar la integración.

Cuando el Pull Request es aceptado, normalmente se realiza un Merge.

---

# Git Flow

Git Flow es una estrategia para organizar el desarrollo utilizando diferentes ramas.

Una estructura típica es:

main

↓

develop

↓

feature/*

Donde:

- Main contiene versiones estables.
- Develop contiene el desarrollo activo.
- Feature contiene nuevas funcionalidades.

---

# Flujo básico de Git

El flujo de trabajo más común es:

Modificar archivos

↓

git status

↓

git add

↓

git commit

↓

git push

Este flujo representa el ciclo básico utilizado durante el desarrollo de un proyecto.

---

# Resumen

- Git es un sistema de control de versiones.
- GitHub es un servicio para alojar repositorios Git.
- Un repositorio almacena el proyecto y su historial.
- Origin es el nombre por defecto del repositorio remoto principal.
- Una Branch representa una línea independiente de desarrollo.
- Un Commit representa una fotografía del proyecto.
- La Staging Area almacena temporalmente los cambios antes del Commit.
- Un Merge integra dos ramas.
- Un Pull Request solicita la integración de una rama dentro de otra.
- Git Flow organiza el desarrollo mediante ramas como Main, Develop y Feature.