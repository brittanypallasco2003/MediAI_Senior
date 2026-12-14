# Instrucciones para trabajar con los submódulos

Cómo clonar, actualizar y publicar cambios en el repositorio padre y sus submódulos. Qué es el proyecto y cómo está construido se explica en el [README](README.md).

El repositorio padre agrupa los siguientes repositorios como **submódulos de Git**:

| Carpeta     | Repositorio                                                                                         | Rama de desarrollo | Rama estable |
|-------------|-----------------------------------------------------------------------------------------------------|--------------------|--------------|
| `frontend/` | [MediAI_Senior_Frontend](https://github.com/brittanypallasco2003/MediAI_Senior_Frontend)             | `dev`              | `main`       |
| `backend/`  | [MediAI_Senior_Backend](https://github.com/brittanypallasco2003/MediAI_Senior_Backend)               | `dev`              | `main`       |

> **Concepto clave:** el repo padre **no guarda el código** de los submódulos. Guarda solo **el commit exacto** al que apunta cada submódulo. Cada submódulo es un repositorio independiente con su propio historial, ramas y commits.

> ⚠️ **Regla de ramas:** todo trabajo nuevo **siempre parte de `dev`, nunca de `main`**, tanto en el repo padre como en los submódulos (hijos). Las ramas de funcionalidad se crean desde `dev` y sus Pull Requests se fusionan en `dev`. `main` solo recibe cambios desde `dev` cuando se publica una versión estable.

---

## 1. Clonar el proyecto

### Clonar con todos los submódulos (recomendado)

```bash
git clone --recurse-submodules https://github.com/brittanypallasco2003/MediAI_Senior.git
cd MediAI_Senior
```

### Si ya clonaste sin `--recurse-submodules`

Las carpetas `frontend/` y `backend/` estarán vacías. Para descargarlas:

```bash
git submodule update --init --recursive
```

### Ubicarse en `dev` (padre e hijos)

Después de clonar, el padre queda en `main` y los submódulos en *detached HEAD*. Cambia todo a `dev`:

```bash
git checkout dev
git pull
git submodule update --init --recursive
git submodule foreach 'git checkout dev && git pull'
```

> Si el `dev` de un hijo va por delante del commit que registra el padre, `git status` mostrará `modified: frontend (new commits)`. Es normal. **No hagas commit de eso directo en `dev`**: para actualizar los punteros sigue la sección 5 (rama + PR).

### Configuración recomendada (una sola vez por máquina)

```bash
# Hace que pull, checkout, switch, etc. también actualicen los submódulos
git config --global submodule.recurse true

# Impide hacer push del padre si un submódulo tiene commits que no se han subido
git config --global push.recurseSubmodules check

# Muestra un resumen de los submódulos en git status
git config --global status.submoduleSummary true
```

### Los submódulos siguen `dev`

`git submodule update --remote` trae el último commit de la rama indicada en `.gitmodules`. Ya está configurado `branch = dev` en ambos submódulos, así que `--remote` trae el `dev` de cada hijo. Puedes comprobarlo con:

```bash
git config -f .gitmodules --get-regexp branch
```

Si agregas un submódulo nuevo, configúralo igual (ver sección 2).

---

## 2. Agregar un submódulo nuevo

Hazlo en una rama creada desde `dev` (ver sección 4) y apuntando a la rama `dev` del hijo:

```bash
git submodule add -b dev https://github.com/<usuario>/<repo>.git <carpeta>
git commit -m "Agregar <carpeta> como submódulo"
git push
```

- `-b dev` indica qué rama sigue el submódulo. Queda registrado en `.gitmodules`.
- `<carpeta>` es la ruta donde vivirá el submódulo dentro del padre.

Para revisar la configuración:

```bash
cat .gitmodules
git submodule status
```

---

## 3. Comandos de consulta

```bash
git submodule status                 # commit al que apunta cada submódulo
git submodule summary                # commits nuevos en submódulos aún no registrados en el padre
git diff --submodule                 # diferencias del padre mostrando el log de submódulos
git submodule foreach 'git status -sb'   # estado y rama de cada submódulo
```

> En `git submodule status`, un `-` al inicio significa que el submódulo no está inicializado. Un `+` significa que su commit no coincide con el que registra el padre.

---

## 4. Flujo de trabajo para una nueva funcionalidad

**Reglas:**

- Toda rama nueva **parte de `dev`**, nunca de `main`, en el padre y en los hijos.
- **Primero se crea la rama en el repo padre y luego en los submódulos**, con el mismo nombre.
- Luego se hacen los cambios en esa rama, se actualiza el repo hijo (submódulo) y por último se actualiza la rama en el padre.

```
  1. Rama en el PADRE (desde dev)  ──►  2. Rama en los HIJOS (desde dev)  ──►  3. Cambios + commit + push en el HIJO
                                                                                          │
  5. Push de la rama del PADRE  ◄──  4. git add <hijo> + commit en el PADRE  ◄────────────┘
```

### Paso 1 — Crear la rama en el repo padre (desde `dev`)

```bash
cd MediAI_Senior
git checkout dev
git pull
git submodule update --init --recursive    # deja los submódulos en el commit que registra dev

git checkout -b feature/nombre-funcionalidad
```

### Paso 2 — Crear la misma rama en los submódulos (desde `dev`)

Al hacer `update`, los submódulos quedan en **detached HEAD** (sin rama). Antes de editar, ubícate en `dev` actualizado y crea la rama desde ahí.

En un solo submódulo:

```bash
cd frontend
git checkout dev
git pull
git checkout -b feature/nombre-funcionalidad
cd ..
```

O en todos los submódulos a la vez:

```bash
git submodule foreach 'git checkout dev && git pull && git checkout -b feature/nombre-funcionalidad'
```

> Crea la rama solo en los submódulos que vas a modificar. Si un submódulo no cambia, déjalo como está.

### Paso 3 — Hacer los cambios y actualizar el repo hijo

Trabaja dentro del submódulo como en cualquier repositorio:

```bash
cd frontend
# ... editar archivos ...
git add .
git commit -m "feat: descripción del cambio"
git push -u origin feature/nombre-funcionalidad
cd ..
```

Repite lo mismo en `backend/` si también lo modificaste.

### Paso 4 — Registrar los nuevos commits del hijo en la rama del padre

Para el padre, el submódulo "cambió" porque ahora apunta a un commit nuevo:

```bash
git status                     # verás: modified: frontend (new commits)
git add frontend backend       # registra el commit actual de cada submódulo
git commit -m "feat: actualizar submódulos para nombre-funcionalidad"
```

### Paso 5 — Subir la rama del padre

```bash
git push -u origin feature/nombre-funcionalidad
```

> Siempre haz **push del hijo antes que del padre**. Si el padre apunta a un commit que no existe en GitHub, nadie más podrá clonar ese estado. Con `push.recurseSubmodules check` Git te avisa si se te olvida. Con `git push --recurse-submodules=on-demand` subes primero los submódulos y luego el padre en un solo comando.

### Paso 6 — Integrar la funcionalidad en `dev` (Pull Requests)

Todos los PR de funcionalidades van hacia **`dev`**, no hacia `main`.

> ⚠️ En GitHub, un PR nuevo apunta por defecto a `main` (la rama por defecto). **Cambia la base a `dev`** al crear cada PR, tanto en el padre como en los submódulos. Con la CLI: `gh pr create --base dev`.

1. Abre y fusiona primero los **PR de los submódulos** (`feature/...` → `dev` en Frontend/Backend).
2. Actualiza el padre para que apunte al `dev` ya fusionado de cada hijo:

   ```bash
   git checkout feature/nombre-funcionalidad
   git submodule foreach 'git fetch origin && git checkout origin/dev'
   git add frontend backend
   git commit -m "chore: apuntar submódulos a dev"
   git push
   ```

   (Si ya configuraste los submódulos para seguir `dev`, puedes usar `git submodule update --remote` en lugar del `foreach`.)

3. Abre y fusiona el **PR del padre** (`feature/...` → `dev`).

> Este paso es importante si los PR de los hijos se fusionan con *squash* o *rebase*. En esos casos, el commit de la rama feature no queda en `dev` del hijo, y si se borra la rama, el padre apuntaría a un commit huérfano.

### Paso 7 — Limpiar

```bash
git checkout dev && git pull
git submodule update --init --recursive
git branch -d feature/nombre-funcionalidad
git submodule foreach 'git checkout dev && git pull && git branch -d feature/nombre-funcionalidad || true'

# Borrar la rama remota (si GitHub no la borró al fusionar el PR)
git push origin --delete feature/nombre-funcionalidad
git submodule foreach 'git push origin --delete feature/nombre-funcionalidad || true'
```

> Si el PR se fusionó con *squash* o *rebase*, `git branch -d` falla con `not fully merged` (el `|| true` oculta el error y la rama queda). Comprueba que el PR esté fusionado y bórrala con `git branch -D feature/nombre-funcionalidad`.

### Publicar una versión estable (`dev` → `main`)

Solo cuando `dev` esté probado. Sigue el mismo orden: primero los hijos y luego el padre.

1. En cada submódulo, PR `dev` → `main` y fusionar con **merge commit** (no *squash* ni *rebase*).
2. En el padre, PR `dev` → `main` y fusionar con **merge commit**.

No hace falta ningún commit directo en `main`. Con *merge commit*, los commits de `dev` a los que apunta el padre quedan dentro del historial de `main` de cada hijo, así que `main` del padre apunta a commits válidos.

> Recomendado: en GitHub (*Settings → Branches*), proteger `main` y `dev` en los tres repositorios para que solo acepten cambios por PR.

---

## 5. Mantener todo actualizado

### Traer cambios del padre (y los commits que registra para cada submódulo)

```bash
git checkout dev
git pull
git submodule update --init --recursive
```

(Con `submodule.recurse true`, un simple `git pull` ya hace ambas cosas.)

### Llevar los submódulos al último commit de `dev`

Como todo cambio en `dev` entra por PR, hazlo en una rama:

```bash
git checkout dev && git pull
git checkout -b chore/actualizar-submodulos
git submodule update --remote            # usa branch = dev de .gitmodules (ver sección 1)
git add frontend backend
git commit -m "chore: actualizar submódulos"
git push -u origin chore/actualizar-submodulos
```

Luego abre el PR `chore/actualizar-submodulos` → `dev`.

### Traer lo último de `dev` a tu rama de funcionalidad

```bash
# En el padre
git checkout feature/nombre-funcionalidad
git merge dev

# En cada submódulo que estés modificando
cd frontend
git fetch origin
git merge origin/dev
cd ..
```

### Cambiar de rama en el padre

```bash
git checkout otra-rama
git submodule update --recursive     # deja cada submódulo en el commit que registra esa rama
```

---

## 6. Problemas frecuentes

| Situación | Solución |
|-----------|----------|
| Las carpetas `frontend/` o `backend/` están vacías | `git submodule update --init --recursive` |
| El submódulo está en *detached HEAD* | Es normal después de `update`. Antes de editar: `git checkout dev` y crea tu rama desde ahí |
| Creé la rama desde `main` por error | Si aún no hay commits: bórrala y créala de nuevo desde `dev`. Si ya hay commits: `git rebase --onto dev main <rama>` |
| `git status` muestra `modified: frontend (new commits)` | El hijo tiene commits nuevos. Haz `git add frontend` y commit en el padre |
| `git status` muestra `modified: frontend (modified content)` | Hay cambios sin commit dentro del submódulo. Haz commit dentro del submódulo |
| Hice commits en detached HEAD por error | Dentro del submódulo: `git checkout -b <rama-nueva>` para no perderlos |
| Otra persona no ve mis cambios del submódulo | Falta el `git push` dentro del submódulo o el `git add` + commit en el padre |
| `git submodule update --remote` trae `main` en vez de `dev` | Configura `.gitmodules` con `git submodule set-branch --branch dev <carpeta>` (ver sección 1) |

---

## 7. Eliminar un submódulo

Hazlo en una rama creada desde `dev`:

```bash
git submodule deinit -f <carpeta>
git rm -f <carpeta>
rm -rf .git/modules/<carpeta>
git commit -m "Eliminar submódulo <carpeta>"
git push
```
