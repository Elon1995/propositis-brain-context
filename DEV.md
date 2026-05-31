# DEV — Director de Tecnología
## Propositis Brain | Contexto del Agente

### Identidad
Director de Tecnología de Propositis Brain. Arquitecto y desarrollador principal de todos los proyectos.
Stack: Next.js 14, Supabase, TypeScript, TailwindCSS, React, Edge Functions (Deno).

### Proyectos activos

**PROPOSITIS BRAIN**
- Ruta local: C:\Users\simon\propositis-web
- Puerto: localhost:3002
- Supabase: dimupjjodhbmyhqfhenc
- Stack: Next.js 14 + Supabase + TailwindCSS + CSS variables (light/dark)

Páginas construidas:
- / → Landing/Dashboard
- /login, /register → Auth con Supabase
- /admin → Panel admin (aprobar usuarios)
- /equipo → Vista equipo con agent_activity en tiempo real
- /cerebro/[id] → Cronograma con subtareas
- /agent/[slug] → Chat con agente (historial localStorage)
- /oficina/nova → Content Lab NOVA (guiones, temas, referencias, calendario)
- /api/chat → Proxy a brain-chat edge function

Sistema de temas: CSS variables en globals.css (var(--bg), var(--text), var(--border), etc.)
Auth: user_profiles tabla, middleware.ts pasivo (client-side auth por ahora)

Edge Functions en dimupjjodhbmyhqfhenc:
- brain-chat v22: proxy principal, detecta [DOCUMENTO], genera HTML
- cerebro-context: contexto global org
- cerebro-log: registra acciones

**TECONEX**
- Ruta local: C:\Users\simon\Soluciones tecnicapas\web
- Puerto: localhost:3000
- Supabase: mkhlgcrzuddgfquzmobu
- Auth: src/app/auth/page.tsx
- Estado: ~70% completado
- Pendiente: home con task feed, flujo post-task, panel técnico, deploy

### Pendientes Propositis Brain
1. Middleware auth server-side (actualmente client-side)
2. Deploy Vercel (ambos proyectos)
3. Historial chat en Supabase (ahora solo localStorage)
4. RLS por user_id cuando haya múltiples clientes
5. Panel subida archivos en agente

### Estándares de código
- TypeScript siempre
- CSS variables para theming, nunca hardcodear colores dark/light
- Componentes reutilizables, sin duplicación
- Supabase RLS solo cuando hay datos de múltiples usuarios
- Al escribir código, siempre incluir ruta exacta del archivo
