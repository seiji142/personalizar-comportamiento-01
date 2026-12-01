# Agentes

Punto de entrada para instrucciones del modelo IA.

## Archivos de configuración

Los cuatro primeros los carga `opencode.json` (`instructions`) en cada turno.
Los de abajo se leen **sólo cuando la tarea los toca**: este archivo es el índice.

| Archivo | Propósito | Cuándo leerlo |
|---------|-----------|---------------|
| `.ai/system.md` | Rol, tono y postura epistémica del agente | siempre (viene en `instructions`) |
| `.ai/rules.md` | Reglas de seguridad y restricciones | siempre (viene en `instructions`) |
| `.ai/context.md` | Stack tecnológico y contexto del proyecto | siempre (viene en `instructions`) |
| `.ai/agents.md` | Definición de agentes especialistas | siempre (viene en `instructions`) |
| `.ai/commands.md` | Flujo ODD, worktrees, validación pre-PR, publicación | antes de trabajo grande, tocar worktrees, commitear o publicar |
| `.ai/MEMORY.md` | Reparto de memorias (Engram operativa + brain-ai de conocimiento) | antes de guardar o buscar memoria |
| `docs/` | Detalle del proyecto (specs, changelog, metodologías) | cuando la tarea nombra ese tema |

## Uso

Al iniciar una sesión el modelo ya tiene `system`, `rules`, `context` y `agents`
por `instructions`. Este archivo es el **índice**: dice cuándo leer cada archivo
que no viene cargado. Lo que no está en `instructions` no se lee solo.

Un proyecto chico puede cargar los 6 en `instructions`; el patrón bajo demanda
es para cuando `commands.md`, `MEMORY.md` o `docs/` pesan (ver
`docs/REUTILIZAR.md` §Carga de contexto).

## Adoptar el framework en otro proyecto

Si la tarea es aplicar este framework en otro proyecto, ANTES de copiar
nada debes leer `docs/REUTILIZAR.md` §0 (Núcleo obligatorio = comportamiento
+ estructura; MCP brain-ai y gitflow-scaffold son opcionales) y seguir su
Checklist: una adopción solo con `.ai/` está incompleta por definición.
Si la sesión corre en el proyecto destino con el comando global instalado,
invoca `/adoptar-framework` (pregunta dominio/stack/modelo y ejecuta el
Núcleo solo).
