# Library with Django

Aplicación web hecha con **Django** para gestionar el catálogo de una librería: libros, autores, géneros, idiomas y ejemplares, con el estado de préstamo de cada ejemplar.

## Funcionalidades

- Listado, detalle y creación de **libros**, **autores**, **géneros** e **idiomas**.
- Gestión de **ejemplares** (`Book_Instance`) con su estado: disponible, prestado, reservado o en mantenimiento, y la fecha de devolución.
- Panel de administración de Django para gestionar todos los modelos.

## Tecnologías

- Python 3
- Django (vistas genéricas basadas en clases y plantillas)
- SQLite

## Estructura

```
├── locallibrary/      # Configuración del proyecto Django
└── catalog/           # App principal
    ├── models/        # Author, Book, BookInstance, Genre, Language
    ├── views/         # Vistas de listado, detalle y creación
    ├── templates/     # Plantillas HTML
    └── urls.py        # Rutas de la app
```

## Cómo ejecutarlo

```bash
git clone https://github.com/Victor050106/Library-with-Django.git
cd Library-with-Django
python -m venv venv
source venv/bin/activate   # En Windows: venv\Scripts\activate
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- Aplicación: http://localhost:8000/
- Panel de administración: http://localhost:8000/admin/

## Autor

- [Victor Torres](https://github.com/Victor050106)
