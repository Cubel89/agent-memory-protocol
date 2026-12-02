# Pendientes — agent-memory-protocol

## Restaurar el arranque de agent-memory en la aplicación

**Contexto:** investigación del 2026-12-01. El servidor está habilitado, pero el comando
`node` no se encuentra en el PATH de la aplicación y el arranque falla con ENOENT.
Usar en la configuración personal la ruta completa del Node instalado, conservando el
argumento del servidor. Después, reiniciar MCP y verificar las llamadas reales a
get_preferences y query_memory. Aplicado: ejecutable Node y SANDBOX_ROOT corregidos en la aplicación, Claude y Claude work; build existente de Code Atlas actualizado. Verificadas conexiones y consultas MCP reales. Queda recargar el catálogo nativo de las sesiones que ya estaban abiertas.

**Referencias:**
- Investigación: `docs/investigaciones/2026-12-01-agent-memory-no-disponible-en-codex.md` (desde la raíz del sandbox).
- Plan: apartado «Actuación propuesta» de esa investigación.

- [x] Desarrollado
- [x] Probado (servidores y configuraciones mediante STDIO; pendiente recarga de las sesiones abiertas)
