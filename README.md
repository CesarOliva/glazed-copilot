<p align="center">
  <img src="docs/readme/banner.jpg" alt="Glazed Copilot: el copiloto que decide contigo" width="100%">
</p>

<h1 align="center">Glazed Copilot</h1>

<p align="center">
  Copiloto de decisiones para la operación de una cadena de café y donas.<br>
  <strong>El código calcula. El agente explica. El gerente decide.</strong>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="DuckDB" src="https://img.shields.io/badge/DuckDB-analytics-FFF000">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white">
  <img alt="PWA" src="https://img.shields.io/badge/PWA-installable-5A0FC8">
  <img alt="MIT" src="https://img.shields.io/badge/License-MIT-2EA44F">
</p>

## Qué es

**Glazed Copilot** es un prototipo funcional para la operación de tienda, construido para
**SOFTEK Road To Tech 2026 — Tienda Inteligente para Retail**.

El gerente pregunta por texto o voz qué pedir, qué se va a tirar, qué se va a agotar y qué
promoción conviene. El backend determinista calcula cada número a partir de las ventas,
inventario, proveedores y calendario. Un runtime de agentes (Agent-Core) explica el porqué y
propone una acción; la decisión final siempre pasa por el gerente.

La regla central del sistema es simple: **el LLM nunca inventa una cifra**. Todo dato sale de
DuckDB/Parquet o de Postgres, y el agente solo puede explicar y proponer sobre esa base.

> Prototipo de hackathon, no un servicio desplegado públicamente. Las capturas de abajo se
> generaron localmente con datos de ejemplo del caso `S030` al `2026-07-19`.

## Capturas

<p align="center">
  <img src="docs/readme/06-conversacion.jpg" alt="Agente conversacional con contexto de tienda" width="23%">
  <img src="docs/readme/02-decisiones.jpg" alt="Decisiones que requieren aprobación y decisiones técnicas" width="23%">
  <img src="docs/readme/03-sucursal.jpg" alt="Vista de sucursal con ventas, clima, KPIs e inventario" width="23%">
  <img src="docs/readme/04-memorias.jpg" alt="Memorias de decisiones y experiencia de la sucursal" width="23%">
</p>

<p align="center"><sub>Agente · Decisiones · Sucursal · Memorias. La PWA es mobile-first y está pensada para usarse en piso.</sub></p>

## El problema

En una tienda de café y donas, la operación diaria mezcla señales que viven en tableros
distintos: ventas por hora, inventario por SKU, fechas de caducidad, tiempos de proveedor,
clima, calendario escolar, promociones y margen. El gerente tiene que decidir rápido con
información incompleta.

Glazed Copilot convierte ese contexto en una lista corta de decisiones explicadas:

- **Qué pedir hoy** y en qué cantidad, con fecha límite y riesgo de desabasto.
- **Qué no pedir** para evitar merma innecesaria.
- **Qué está por caducar** y qué opciones existen (pedido, traslado, rebaja).
- **Qué promoción conviene** y cuáles no tienen evidencia suficiente.
- **Qué cambió** respecto al pronóstico y qué alertas requieren atención.

## Las cinco ventanas

| Ventana | Para qué sirve |
|---|---|
| **Agente** | Chat con contexto de tienda, voz push-to-talk, tarjetas de análisis y decisiones pendientes. |
| **Decisiones** | Separa lo que requiere aprobación humana de lo que ya está calculado y listo para aceptar. |
| **Sucursal** | Ayer / hoy / mañana: ventas esperadas y reales, clima, KPIs, inventario y pedidos en camino. |
| **Memorias** | Registro de decisiones, motivos de rechazo y experiencia acumulada de la sucursal. |
| **Alertas** | Problemas operativos y de integridad de datos, ordenados por impacto en dinero. |

## Arquitectura

```mermaid
flowchart LR
  U[Gerente<br/>PWA React] --> W[nginx<br/>web]
  W -->|/api/v1| B[FastAPI<br/>hexagonal]
  B -->|SQL| D[(DuckDB + Parquet)]
  B -->|casos, propuestas, usuarios| P[(Postgres 16)]
  B -->|REST| C[Agent-Core]
  C -->|tools /internal/v1| B
  C --> L[MiniMax<br/>LLM]
  B --> V[MiniMax<br/>voz]
  E[ETL + forecast] --> D
```

| Capa | Responsabilidad |
|---|---|
| `frontend/` | PWA React + TypeScript + Vite + Tailwind. Mobile-first, cinco ventanas, chat y voz. |
| `backend/` | FastAPI hexagonal: dominio, casos de uso, puertos, adaptadores, métricas puras y API pública/interna. |
| `agent-core/` | Submódulo con el runtime de agentes y el perfil vertical `glazed`. |
| `data/` | ETL reproducible con DuckDB y job de pronóstico GLM Poisson; genera Parquet y `glazed.duckdb`. |
| `cli/` | Cliente de terminal de la API pública. |
| `infra/` | Docker Compose, Dockerfiles, nginx y configuración opcional de Traefik. |

### Principios de diseño

1. **Números deterministas.** Cada cifra viene de `MetricsPort`; el agente no calcula.
2. **Herramientas, no alucinación.** Agent-Core consulta `/internal/v1/*` para leer datos y crear propuestas.
3. **Humano en el loop.** Ninguna acción se ejecuta sola; N1 solo etiqueta los casos más seguros.
4. **Trazabilidad.** Caso, propuesta, decisión, ejecución y resultado quedan ligados por `case_id`.
5. **Honestidad estadística.** Los supuestos y límites se muestran en los reportes y en la UI.

## Motor de decisión

El corazón del sistema es un paquete de métricas puras sobre DuckDB. No llama a un LLM.

| Pieza | Qué hace |
|---|---|
| **Pronóstico** | GLM Poisson por tienda × SKU × día, con día de la semana, feriado, vacaciones y promociones planeadas. Objetivo de reorden: cuantil p74. |
| **Demanda censurada** | En días con quiebre, estima la demanda real a partir de las horas sin stock y la tasa horaria de días sin quiebre. |
| **Política de inventario** | Newsvendor para vida útil ≤ 1 día; order-up-to hasta la próxima entrega para 2–14 días; `(s,S)` para no perecederos. |
| **Costo de decisión** | Beneficio neto, merma esperada, venta perdida y costo de inacción con bandas low/mid/high. |
| **Confianza** | Replay de 28 días con ventana de resultado de 3 días; reporta `score` y `n_backtest`. |
| **Tiers** | N0 / N1 / N2 / N3 calculados en código, con razones explícitas. |
| **Acciones** | `place_order`, `skip_order`, `adjust_order_qty`, `transfer_stock`, `markdown_end_of_day`, promociones y tareas de corrección de datos. |

La UI nunca muestra una recomendación sin contexto: incluye problema, impacto, confianza,
fecha límite, alternativas y, cuando aplica, la advertencia de mínimo de compra del proveedor.

## Seguridad y control

- La `MINIMAX_API_KEY` vive solo en el backend; el navegador nunca la recibe.
- La voz (STT/TTS) se proxifica por el backend para mantener la clave fuera del cliente.
- La sesión usa cookie firmada; se puede añadir Basic Auth y Traefik delante de la app.
- N1 no se ejecuta sola: etiqueta los casos más seguros, pero la aprobación sigue siendo humana.
- `.env` no se versiona; los secretos se inyectan por entorno.

## Resultados

Dos evaluaciones fuera de muestra respaldan el diseño. Ambas están documentadas y son
reproducibles:

- [Pronóstico holdout v1](docs/results/forecast-holdout-analisis-v1.md): 73 días, 129,541
  observaciones tienda-SKU-día sin censura.
- [Contrafactual del periodo de prueba](docs/results/holdout-counterfactual/holdout-counterfactual-v1.md):
  37 tiendas, 73 días, comparación entre lo que hicieron las tiendas (A) y el sistema (B).

| Métrica | Resultado |
|---|---:|
| WAPE del pronóstico GLM Poisson | **29.8 %** (promedio móvil: 35.7 %; ingenuo: 46.8 %) |
| MASE | **0.86** |
| Cobertura de banda p10–p90 | **88.0 %** |
| Margen neto simulado, A → B | **+$158,887 (+7.2 %)** |
| Ventas perdidas | **−58.6 %** |
| Merma al costo | **+40.1 %** |
| Flujo de caja | **+6.3 %** |

<p align="center">
  <img src="docs/results/holdout-counterfactual/a_diferencia_acumulada.png" alt="Diferencia acumulada entre el sistema y la operación real" width="88%">
</p>

**Lectura honesta:** el sistema vende más y pierde menos ventas, pero también tira más producto
y compra más. La mejora viene de atender demanda que la operación real perdía por faltantes, no
de gastar menos. La cifra principal depende del supuesto de demanda censurada: al 78 % de esa
corrección la mejora es **+$78,415**; al 50 % es **−$47,637**; al 0 % es **−$269,462**. No es una
garantía de ahorro. Además, la mejora está concentrada: SUP03 aporta el 109 % del total y B es
peor en 7 de 37 tiendas (−$7,052 en conjunto).

## Stack

| Área | Tecnología |
|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 3, React Router 7, Vitest, PWA |
| Backend | Python 3.12, FastAPI, Pydantic, DuckDB, PostgreSQL 16, psycopg |
| Agentes | Agent-Core (submódulo), MiniMax LLM/STT/TTS, Backboard opcional para memoria |
| Datos | DuckDB, Parquet, ETL reproducible, job de pronóstico GLM Poisson |
| Infra | Docker Compose, nginx, Traefik opcional, Makefile |
| CLI | Python, Typer, Rich, httpx |

## Cómo correrlo

### Requisitos

- Docker con Compose v2.24+
- `make`, `git`
- ~4 GB de RAM para el stack y ~3 GB adicionales para construir los datos
- Una API key de MiniMax
- Para desarrollo: Python 3.12+ y Node 22.12+

### Arranque local

```sh
git clone --recurse-submodules https://github.com/CesarOliva/glazed-copilot.git
cd glazed-copilot

cp .env.example .env
# edita MINIMAX_API_KEY, POSTGRES_PASSWORD y, si usas auth, GLAZED_SESSION_SECRET

make data          # construye data/clean/glazed.duckdb y data/forecast/out/forecast.parquet
make up LOCAL=1    # sin Traefik; web en http://localhost:8080
```

En modo local por HTTP, pon `GLAZED_COOKIE_SECURE=false`. `LOCAL=1` no añade TLS ni Basic
Auth; no expongas ese puerto directamente a internet.

Si clonaste sin `--recursive`:

```sh
make submodules
```

Para un servidor con Traefik:

```sh
make up
```

Configura `GLAZED_PUBLIC_HOST`, `TRAEFIK_NETWORK` y `GLAZED_WEB_BASICAUTH` en `.env`. Toda la
configuración está documentada en [`.env.example`](.env.example).

### Usuarios y login

Con `GLAZED_AUTH_REQUIRED=true` necesitas al menos un usuario. Las contraseñas se leen por
stdin, nunca por argumentos:

```sh
C="docker compose -f infra/docker-compose.yml --env-file .env exec -T backend"
printf '%s' 'una-contraseña-fuerte' | $C python -m glazed_backend.scripts.users add \
  --email admin@example.com --name "Admin" --role admin --stores S001,S002 --password-stdin
$C python -m glazed_backend.scripts.users list
```

También puedes definir `GLAZED_ADMIN_EMAIL` y `GLAZED_ADMIN_PASSWORD` para que el backend cree
o actualice ese admin al arrancar. `GLAZED_DEMO_LOGIN=true` habilita un selector sin contraseña:
solo para demos, nunca en un despliegue real.

### Desarrollo con recarga

```sh
make deps
make api           # backend en http://localhost:8100

# en otra terminal
cd frontend
npm run dev        # Vite en http://localhost:5173, proxy /api -> :8100
```

### Variables importantes

| Variable | Uso |
|---|---|
| `MINIMAX_API_KEY` | Requerida para LLM, voz y clasificador. |
| `POSTGRES_PASSWORD` | Contraseña real de Postgres; se fija en el primer `make up`. |
| `GLAZED_SESSION_SECRET` | Requerida con `GLAZED_AUTH_REQUIRED=true`. |
| `GLAZED_PUBLIC_HOST` / `TRAEFIK_NETWORK` | Ruteo con Traefik. |
| `GLAZED_WEB_BASICAUTH` | Basic auth delante de la app. |
| `BACKBOARD_API_KEY` | Opcional: memoria de experiencia por sucursal. |
| `GLAZED_VOICE` | `false` desactiva STT/TTS. |

## Estructura del repositorio

```text
backend/                 FastAPI hexagonal + métricas puras + pruebas
frontend/                PWA React + chat + ventanas del copiloto
agent-core/              submódulo: runtime de agentes (rama vertical/glazed)
vendor/dataset-road2tech/ submódulo: CSV crudos del dataset
data/                    ETL DuckDB + forecast GLM Poisson reproducible
cli/                     cliente de terminal
infra/                   Compose, Dockerfiles, nginx
docs/                    arquitectura y reportes de resultados
```

## Pruebas

```sh
make test              # backend + cli + ETL/forecast + frontend

# o por separado
make backend-test
make cli-test
make etl-test
make frontend-test

# validar Compose
docker compose -f infra/docker-compose.yml --env-file .env.example config -q
```

Las pruebas de integración del backend usan `data/clean/glazed.duckdb` y el dataset crudo; se
saltan solas si `make data` no se ha corrido.

## Limitaciones conocidas

- El holdout es el final del pico de verano; no representa invierno ni otra estacionalidad anual.
- La demanda en días con quiebre es **estimada**, no observada. Es el supuesto más importante del
  contrafactual.
- La simulación aplica todas las recomendaciones sin criterio del gerente: no modela rechazos,
  ajustes ni demoras de aprobación.
- Algunas acciones (traslados, rebajas y promociones) usan supuestos de costo o elasticidad; no
  todas se generan todavía como opciones completas.
- El dataset es sintético y no responde a las decisiones del sistema.
- N1 no se ejecuta automáticamente: el sistema etiqueta el caso, pero la aprobación sigue siendo
  humana.

## Documentación

- [Arquitectura](docs/architecture.md)
- [Pipeline de datos](data/README.md)
- [Pronóstico holdout](docs/results/forecast-holdout-analisis-v1.md)
- [Contrafactual del periodo de prueba](docs/results/holdout-counterfactual/holdout-counterfactual-v1.md)

## Licencia

MIT. Ver [LICENSE](LICENSE). Agent-Core también es MIT; el dataset crudo pertenece a sus
organizadores y se usa bajo sus términos.
