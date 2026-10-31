<div align="center">

# ParkLink — Back-End (primera versión)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-yellow.svg)](LICENSE)

Primera versión del back-end de **ParkLink**: estructura inicial de rutas, modelos
y servicios del sistema de gestión de parqueaderos.

</div>

---

## Descripción

Este repositorio conserva el primer avance del back-end: la organización por capas
(configuración, base de datos, modelos, rutas y servicios) que después evolucionó
hasta la versión final, con autenticación JWT, pruebas automatizadas e integración
continua.

## Qué incluye

- **Modelos**: usuario, vehículo, celda, turno, acceso, visitante, novedad, alerta,
  configuración y log de auditoría.
- **Rutas**: autenticación, accesos, celdas, alertas, historial, KPIs, tendencias,
  notificaciones, semáforo y panel de control.
- **Servicios**: autenticación y gestión de vehículos.
- **Migraciones** de Alembic y datos de prueba con `seed.py`.

## Estructura

```
app/
├── config/settings.py        Configuración por entorno
├── database/database.py      Conexión e inicialización
├── controllers/              Lógica de los endpoints
├── middlewares/roles.py      Control de permisos
├── models/                   Entidades del dominio
├── routes/                   Blueprints por módulo
└── services/                 Reglas de negocio
migrations/                   Migraciones de Alembic
run.py                        Punto de entrada
seed.py                       Datos de prueba
```

## Cómo ejecutarlo

```bash
python -m venv venv
venv\Scripts\activate         # Windows
pip install -r requirements.txt
python seed.py
python run.py
```

## Repositorios relacionados

- Versión final del back-end: [parklink-backend](https://github.com/sara051106garzon-boop/parklink-backend)
- App móvil: [parklink-app](https://github.com/sara051106garzon-boop/parklink-app)

## Autor

**Sara Garzón** · [github.com/sara051106garzon-boop](https://github.com/sara051106garzon-boop)

## Licencia

Este proyecto está bajo la licencia [MIT](LICENSE).
