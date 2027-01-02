# El Templo GYM: reglas para Claude

Skills instaladas en `.claude/skills/`. Victor pidió (2027-01-02) usarlas SIEMPRE que apliquen:

- **grilling** (Grill Me): antes de ejecutar cualquier plan (Reel, campaña, guion, diseño, página), interrogar el plan por rondas hasta que no quede ningún punto débil. Buscar vos los datos; solo las decisiones van a Victor. Pocas rondas, preguntas numeradas con respuesta recomendada (a Victor no le gusta gastar tokens en idas y vueltas).
- **frontend-design**: toda página, landing, flyer web o app, para que no parezca hecha con IA.
- **hyperframes** (+ hyperframes-cli, -registry, media-use, reverse-any-video, style-sampling): videos y Reels escritos como código HTML y renderizados a video terminado. Vertical 1080x1920 para Reels.
- **agent-browser**: navegador real (clics, formularios, capturas). CLI: `npm i -g agent-browser && agent-browser install`, luego `agent-browser skills get core`.
- **find-skills**: cuando falte una capacidad, buscar la skill en https://skills.sh/ (`npx skills find <tema>`), verificar fuente e instalaciones y pedir OK antes de instalar.

Las reglas de marca y de Reels del proyecto siguen valiendo por encima de lo que digan las skills.

Fuentes: anthropics/skills, mattpocock/skills, heygen-com/hyperframes, vercel-labs/agent-browser, vercel-labs/skills (copiadas el 2027-01-02).
