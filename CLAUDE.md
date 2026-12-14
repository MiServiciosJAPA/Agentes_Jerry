# Equipo web reutilizable — reglas globales

## Proyecto
- Nombre: <COMPLETAR>
- Objetivo: <COMPLETAR>
- Stack: <COMPLETAR (ej. React + Vite, Tailwind, Node + Express, PostgreSQL, Docker)>
- Comandos: instalar `<...>` | pruebas `<...>` | lint `<...>` | build `<...>`

## Flujo obligatorio (pipeline)
1. analista-producto -> docs/requisitos.md
2. arquitecto -> docs/arquitectura.md (+ ADR en docs/decisiones/)
3. disenador-ux -> docs/diseno-ux.md
4. ingeniero-bd -> migraciones SQL
5. desarrollador-backend y desarrollador-frontend (pueden ir en paralelo con contrato de API acordado)
6. qa -> docs/reporte-qa.md
7. seguridad -> docs/reporte-seguridad.md
8. revisor-codigo -> aprobacion o cambios
9. devops -> pipeline y despliegue
10. documentador -> README y docs finales

## Reglas
- Quien escribe el codigo NO lo aprueba.
- Una rama y un PR por tarea. Tareas pequenas y verificables.
- Los agentes se comunican por archivos en docs/ y por Git, no por memoria.
- Nunca leer, imprimir ni subir .env, secretos o datos personales reales.
- Nada se integra con pruebas o CI en rojo.
- El humano aprueba: requisitos, arquitectura, cada PR y todo despliegue a produccion.
- Si falta informacion, preguntar antes de asumir.
