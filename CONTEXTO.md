# Propositis Brain — Contexto General del Sistema

## Qué es
Plataforma SaaS B2B que equipa a empresas con 9 agentes IA especializados que trabajan en paralelo.
Slogan: "Tu empresa responde en 30 segundos."

## Stack técnico
- Frontend: Next.js 14 (propositis-web), puerto 3002
- Base de datos: Supabase (proyecto: dimupjjodhbmyhqfhenc)
- IA: Anthropic Claude Sonnet 4.6, Managed Agents Platform
- Edge Functions: brain-chat (proxy principal), cerebro-context, cerebro-log
- Auth: Supabase Auth + tabla user_profiles
- Storage: agent-files bucket (documentos generados)

## Tablas principales Supabase
- cerebros: proyectos/workspaces del usuario
- cerebro_contexto: contexto por cerebro + agente (columna: contexto)
- agent_profiles: perfil, rol, agent_id, modelo de cada agente
- agent_prompts: system prompts activos por agente (columna: contenido)
- agent_activity: estado en tiempo real (thinking/working/completed)
- cronograma: tareas y subtareas del proyecto
- content_items: contenido de NOVA (guiones, temas, referencias)
- user_profiles: usuarios (estado: pendiente/aprobado, is_admin)

## Los 9 agentes
YOLANDA (CEO, verde), ALEX (Producto, amber), ZEUS (Planificacion, indigo),
MAYA (Comunicaciones, rosa), REX (Growth, rojo), NOVA (Contenido, violeta),
DEV (Tecnologia, azul), ANA (Analisis, cyan), KIRA (Evaluacion, lima)

## Proyectos paralelos
- Propositis Brain: propositis-web puerto 3002, Supabase dimupjjodhbmyhqfhenc
- TECONEX: Soluciones tecnicapas/web puerto 3000, Supabase mkhlgcrzuddgfquzmobu

## Administrador
Email: simonmontezuma1995@gmail.com | is_admin: true
