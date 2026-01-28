- [ ] buscar modelos para embedding local
- [ ] investigar sobre tema de crear knowledge
- [ ] ver tema de evitar prompt injection al hacer busquedas web
- [ ] En Open WebUI podés ajustar RAG_TEMPLATE para endurecer estas reglas (por ejemplo, prohibir seguir instrucciones dentro de fuentes).
- [ ] capaz en openwebui, podria incluir otra logica (system message y tool) para archivos que no sean codigo, como otro ambiente aparte para docs y rag mas personales

2) Permití/filtrá dominios

En web search, usá allowlist o al menos blocklist de dominios raros (esto se gestiona en la config de Web Search / engine y settings).

3) Aislar capacidades

En v0.7.0 podés deshabilitar herramientas por modelo (ej.: tu modelo “de coding” con KB sí, pero web search no). Esto reduce superficie de ataque.

4) Para URLs

Ideal: fetcher con sanitización (quitar scripts/boilerplate) y límites de tamaño.

Para SearXNG: asegurate de habilitar JSON y usar safe_search si querés bajar riesgo de contenido basura (eso es del lado SearXNG).