# Arise System

Aplicación web personal de productividad y hábitos gamificada estilo RPG, inspirada en **El Sistema** de *Solo Leveling*.

## Stack Tecnológico

- **Frontend:** React + Vite + Tailwind CSS v4 (tokens CSS semánticos, arquitectura feature-based, componentes reutilizables en `shared/` con objetivos táctiles `>= 48px`).
- **Backend:** Node.js + Express + PostgreSQL (arquitectura por capas `routes -> controller -> service -> repository`, validación con Joi y migraciones SQL secuenciales).
- **Seguridad:** Autenticación privada con JWT + bcrypt y vista pública opcional de solo lectura (`/hunter/:username`) libre de notas privadas.

## Módulos del MVP

1. **Status Window (Panel del Jugador):** Nivel, barra de XP, Rango (`E`–`S`), Título equipado, racha diaria y 5 atributos reales (`Fuerza`, `Vitalidad`, `Agilidad`, `Intelecto`, `Disciplina`) calculados desde la base de datos.
2. **Misiones Diarias y Hábitos:** Checklist configurable, ganancia de XP por atributo y sistema de cierre del día con penalización.
3. **Dungeons y Logros:** Metas grandes por etapas con recompensas de XP, insignias y títulos desbloqueables.
4. **Bitácora y Estadísticas:** Historial real semanal/mensual y perfil público compartible de solo lectura.

## Flujo de Ramas (Git Flow)

- `main`: releases estables.
- `dev`: rama principal de integración.
- `feat/*`: ramas de desarrollo por módulo/fase integradas hacia `dev`.
