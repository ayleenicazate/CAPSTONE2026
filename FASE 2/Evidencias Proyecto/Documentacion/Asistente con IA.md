# Asistente con IA

El asistente responde preguntas en lenguaje natural sobre una estación y escribe un informe semanal. Funciona con
dos proveedores, que se eligen solos según la clave configurada:

| Proveedor | Clave | Modelo por defecto | Cómo se llama |
|---|---|---|---|
| Claude (Anthropic) | `sk-ant-api03-...` | `claude-opus-5-5` | API oficial para C# (paquete NuGet `Anthropic`) |
| Groq | `gsk_...` | `openai/gpt-oss-120b` | API compatible con OpenAI (`Ai/GroqClient.cs`) |

Groq (groq.com) corre modelos abiertos como Llama. No es lo mismo que Grok, el modelo de xAI. `AI_PROVIDER` y
`AI_MODEL` permiten elegir otro proveedor o modelo.

**No reemplaza a BigQuery ML.** BigQuery ML aprende de los datos (pesos, grupos, anomalías). El asistente no aprende:
lee los resultados ya calculados y los explica, los conecta y recomienda acciones.

## Qué hace

| Función | Dónde | Quién |
|---|---|---|
| Preguntas ("¿cuándo va a necesitar riego?") | Análisis → Asistente AgroSense | Cualquier miembro |
| Preguntas por Telegram: `/pregunta ¿cuánta agua usamos esta semana?` | Chat vinculado a la estación | Quien esté en el chat |
| Informe semanal automático | Lunes 8:00 (hora de Chile), por Telegram | Estaciones con avisos activados, salvo las de prueba |
| Informe a pedido ("Generar ahora" / "Generar y enviar") | Análisis | Administradores |
| Cultivo de la estación (para comparar con rangos típicos) | Análisis → Cultivo | Administradores |
| Ver qué datos lee la IA | Análisis → Qué datos lee la IA | Cualquier miembro |

## Cómo evita inventar

En cada consulta, `Ai/AiContextBuilder.cs` arma un resumen en texto con los datos guardados. Las instrucciones le
piden a Claude usar solo ese resumen, citar cifras con unidad y fecha, y presentar como hipótesis lo que los datos no
confirman. El resumen incluye:

- configuración y cultivo de la estación;
- lecturas actuales y alertas activas;
- los últimos 7 días por día;
- los riegos, marcando las fallas;
- el pronóstico del terreno;
- los pronósticos ARIMA de 24 h;
- los cinco estudios de BigQuery ML.

El mismo resumen se ve en el panel ("Qué datos lee la IA").

## Costo y límites

- **Claude:** `claude-opus-5-5` (US$4 por millón de tokens de entrada y US$20 por millón de salida). El resumen va con
  caché de prompts, así que las preguntas seguidas sobre la misma estación cuestan menos. Si el modelo principal
  declinara responder, el mismo pedido lo atiende `claude-opus-4-8` (`server-side-fallback`).
- **Groq:** tiene un nivel gratuito con límites de solicitudes por minuto y por día. Revisen los límites del modelo en
  la consola de Groq.
- **Tope:** 40 preguntas por estación al día (`AI_DAILY_QUESTIONS`). Los informes no cuentan.
- **Registro:** cada uso queda en la tabla `ai_interactions` con sus tokens de entrada y salida, para calcular el gasto.

## Configurar la clave

1. Crea la clave: en https://platform.claude.com → **API Keys** (Claude, empieza con `sk-ant-api03-`, requiere
   crédito) o en https://console.groq.com → **API Keys** (Groq, empieza con `gsk_`).
2. Guárdala **solo en el servidor**. Este comando la pide sin mostrarla en pantalla:

   ```bash
   ssh root@<IP-del-servidor>
   cd /opt/agrosense
   read -rs -p "Clave de la IA: " K; echo
   sed -i '/^AI_API_KEY=/d' .env.prod && echo "AI_API_KEY=$K" >> .env.prod && unset K
   docker compose -f docker-compose.prod.yml --env-file .env.prod up -d api
   ```

3. Comprueba en Análisis que el asistente diga "N de 40 preguntas hoy".

Nunca pongas la clave en el repositorio, en el frontend ni en un chat. Si se filtra, revócala en la consola y crea otra.

Sin clave el asistente queda desactivado y el resto de la app funciona igual.

## Archivos

| Archivo | Qué hace |
|---|---|
| `Ai/AiContextBuilder.cs` | Resumen de datos que lee la IA |
| `Ai/AgroAssistant.cs` | Llamada a la IA (Claude o Groq), tope diario, registro de tokens |
| `Ai/GroqClient.cs` | Cliente de Groq |
| `Ai/AssistantEndpoints.cs` | `GET /assistant`, `POST /assistant/ask`, `POST /assistant/report`, `PUT /assistant/crop`, `GET /assistant/context` |
| `Ai/WeeklyReportWorker.cs` | Informe semanal automático |
| `Notifications/TelegramBotWorker.cs` | Comando `/pregunta` |
| `src/components/analysis/AssistantSection.tsx` | Chat, cultivo, informe y datos en el panel |
