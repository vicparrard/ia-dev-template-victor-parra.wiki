### Contexto
Agente RAG (patrón ReAct) que responde consultas sobre las reglas de negocio del PRD "Historial de Transacciones · LegacyPay". Vive en `app/agent/` (`tools.py`, `loop.py`, `logger.py`) sobre la rama `proyecto-final` del repo (`ia-dev-template-victor-parra`). Es para cualquiera que necesite validar rápido una regla del PRD (rango de días, filtros, qué datos no se exponen) sin tener que leer el documento completo.

### Estado actual
**Funciona:**
- Mock LLM (`app/mock_llm.py`) simulando la API de OpenAI en `localhost:8001`, determinístico, sin costo de tokens.
- Loop ReAct (`app/agent/loop.py`) con 2 barandas explícitas: scope (`SYSTEM_PROMPT` responde solo sobre el PRD, dice "fuera de alcance" para el resto) y budget (`MAX_STEPS = 5`).
- Tool `buscar_regla_prd` (retriever lexical con ±3 líneas de contexto, máx. 3 hits, maneja PRD inexistente y término vacío).
- Logger de auditoría en `logs/agent_run.jsonl` (timestamp, step, tool, args, resultado truncado).
- Eval set (`evals/eval_agent.py`) y CI (lint, type check, security scan, tests con cobertura) en verde.

**Qué NO cubre:**
- El caso `rango-90-dias` del eval set falla de forma conocida: la heurística de extracción de keyword del Mock LLM descarta "historial" (stopword) y busca "máximo", matcheando con el criterio de filtro de monto en vez de la regla de 90 días — limitación del retriever puramente lexical + heurística simple, no del agente en sí. Detalle completo en `AI_USAGE.md`.
- Sin manejo de sinónimos o paráfrasis: si el término de búsqueda no aparece literal en el PRD, no hay match aunque la regla exista con otras palabras.

**Qué corre en CI:** ruff, mypy, bandit y pytest con cobertura mínima 60% — todo en verde en la última corrida. Tuvimos que agregar el extra `pydantic[email]` a `pyproject.toml` porque `EmailStr` en `app/schemas/models.py` rompía la colección de tests en un entorno limpio.

**Qué se probó a mano:** consultas reales por CLI (`run_agent(...)`) contra el mock, incluyendo el caso adversarial ("¿cuál es la capital de Francia?" → responde "fuera de alcance" correctamente), verificadas contra el log de auditoría en tres sesiones distintas.

### Mejora propuesta
**Qué:** reemplazar (o complementar) el retriever lexical por uno con embeddings.
**Por qué importa:** el matching actual es frágil ante variaciones de fraseo — como se ve en el caso `rango-90-dias` — y esa fragilidad va a empeorar si el PRD crece o si se agregan más documentos de conocimiento.
**Cómo empezarías:** indexar `docs/prd/PRD.md` en chunks con un modelo de embeddings local (p. ej. `sentence-transformers`), calcular similaridad coseno contra la pregunta del usuario, y mantener el retriever lexical actual como fallback si no hay embedding disponible (para no perder el modo mock/determinístico usado en tests).
**Esfuerzo estimado:** M (2-3 días) — incluye elegir el modelo de embeddings, indexar, adaptar `buscar_regla_prd`, y actualizar el eval set con casos que specíficamente prueben sinónimos.

### Recursos
- Rama: `proyecto-final` en https://github.com/vicparrard/ia-dev-template-victor-parra
- `README.md` (arquitectura, cómo probarlo en 5 min, criterios de aceptación)
- `AI_USAGE.md` (entradas 1-5, incluye el diagnóstico completo del caso `rango-90-dias`)
- `postmortem_final.md`
- `docs/prd/PRD.md` (base de conocimiento del agente)