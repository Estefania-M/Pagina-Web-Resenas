# Baños de Beauchef

Aplicación web para encontrar y evaluar los baños de la Facultad de Ciencias Físicas y Matemáticas de la Universidad de Chile. Permite comparar los baños de Beauchef 850 y 851, consultar los cinco mejor evaluados y compartir reseñas con la comunidad.

**Python · Django 4.2 · SQLite · HTML · CSS · JavaScript · Bootstrap**

![Página de inicio de Baños de Beauchef](img/home1.png)

## Recorrido por la aplicación

### Explorar el campus

La página de inicio muestra las cinco reseñas más recientes. Para buscar un baño, puedes explorar cada ubicación o consultar las recomendaciones ordenadas por puntuación general.

| Últimas reseñas | Cinco baños mejor evaluados |
|:---:|:---:|
| ![Accesos y últimas reseñas en la página de inicio](img/home2.png) | ![Baños ordenados por puntuación general](img/top_bannos.png) |
| **Beauchef 850** | **Beauchef 851** |
| ![Listado de baños de Beauchef 850](img/bannos_850.png) | ![Listado de baños de Beauchef 851](img/bannos_851.png) |

### Consultar y publicar reseñas

Cada reseña incluye una observación y cuatro puntuaciones de **1 a 5 estrellas**. La aplicación calcula la nota general de la reseña promediando la limpieza, la comodidad, la disponibilidad del baño y la presencia de insumos como jabón y papel higiénico.

| Ficha del baño | Nueva reseña |
|:---:|:---:|
| ![Puntuaciones por criterio y opiniones sobre un baño](img/profile_banno.png) | ![Formulario para seleccionar un baño y evaluar los cuatro criterios](img/send_resenna.png) |

### Participar en la comunidad

Puedes filtrar las reseñas por ubicación, ordenarlas de más recientes a más antiguas o a la inversa y comentar las publicaciones. Desde tu perfil puedes consultar, editar y eliminar tus propias reseñas.

| Reseñas y comentarios | Perfil de usuario |
|:---:|:---:|
| ![Filtros, puntuaciones y comentarios de una reseña](img/watch_resenna.png) | ![Perfil con las reseñas publicadas y sus opciones de edición](img/profile.png) |

<details>
<summary>Ver registro, inicio de sesión y selección de avatar</summary>

| Registro | Inicio de sesión |
|:---:|:---:|
| <img src="img/register.png" alt="Formulario de registro" width="240"> | <img src="img/login.png" alt="Formulario de inicio de sesión" width="380"> |

![Selector de imágenes para el perfil](img/change_profile_photo.png)

</details>

## Arquitectura

El proyecto sigue el patrón **Modelo–Vista–Plantilla (MVT)** de Django. Los modelos representan los datos en SQLite, las vistas procesan las solicitudes y las plantillas generan las páginas HTML. El código se organiza en tres aplicaciones.

| Aplicación | Responsabilidad |
|---|---|
| [`bannos`](banos_beauchef/bannos/) | Ubicaciones, fichas de baños, puntuaciones y recomendaciones. |
| [`resenna`](banos_beauchef/resenna/) | Publicación y edición de reseñas, cálculo de puntuaciones, filtros y comentarios. |
| [`usuarios`](banos_beauchef/usuarios/) | Registro, autenticación, perfiles y selección de avatar. |

## Ejecución local

Necesitas Git y Python 3 con `pip` y `venv`. Las versiones de las dependencias están en [`requirements.txt`](requirements.txt).

### 1. Clonar el repositorio y crear un entorno virtual

```bash
git clone https://github.com/Estefania-M/Pagina-Web-Resenas.git
cd Pagina-Web-Resenas
python -m venv .venv
```

Si tu sistema utiliza `python3`, usa `python3 -m venv .venv` para crear el entorno.

### 2. Activar el entorno virtual

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux o macOS**

```bash
source .venv/bin/activate
```

### 3. Instalar las dependencias y preparar la base de datos

Desde la raíz del repositorio, instala las dependencias. Luego entra en la carpeta que contiene `manage.py` y aplica las migraciones.

```bash
python -m pip install -r requirements.txt
cd banos_beauchef
python manage.py migrate
```

### 4. Cargar los datos de ejemplo

En una base de datos nueva, ejecuta este comando una sola vez para cargar 7 ubicaciones, 10 baños, 5 usuarios y 15 reseñas.

```bash
python manage.py loaddata fixtures/ubicacion.json fixtures/banno.json fixtures/user.json fixtures/resenna.json
```

### 5. Iniciar el servidor

```bash
python manage.py runserver
```

Abre [la página de inicio](http://127.0.0.1:8000/home/). Para probar la aplicación, entra en [Baños recomendados](http://127.0.0.1:8000/recommendedBannos/) y selecciona un baño para revisar sus puntuaciones. Si quieres publicar una reseña, [crea una cuenta](http://127.0.0.1:8000/register/) e [inicia sesión](http://127.0.0.1:8000/login/).

## Alcance de la entrega

El proyecto académico está finalizado. Se implementó la evaluación de los baños mediante estrellas. La votación positiva o negativa sobre las reseñas de otros usuarios quedó pendiente.

[Consultar el informe del segundo sprint](https://drive.google.com/file/d/1poPc6QAf__qSe2ocx9wLzqbLW933WcB2/view?usp=sharing)

## Equipo y créditos

Proyecto desarrollado por el **Grupo 01** en el curso **CC4401 — Ingeniería de Software** de la Universidad de Chile, durante el semestre de otoño de 2023.

- Estefanía Muñoz
- Sebastián Henríquez
- Vicente Olivares
- Ernesto Tapia
- Andrea Trigo

Diseño inspirado en [TemplateMo](https://templatemo.com/). Video de portada de [FCFM-UChile TV](https://www.youtube.com/watch?v=JUpuVzuub8Y).
