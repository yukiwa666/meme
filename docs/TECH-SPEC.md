# TECH-SPEC — MemeMatch

Версия: 1.0 · Этот документ — единственный источник технических решений. При изменении контрактов обновлять разделы 4–5 в той же задаче.

## 1. Архитектура

```
[Приложение Expo] ── text / audio ──► [API: Hono на Node 20]
                                        │
                                        ├─ (audio) ──► Whisper API ──► text
                                        │
                                        ├─ text ──► LLM (structured JSON)
                                        │             ├─ safe=false ──► 422 refusal
                                        │             ├─ mode=template ──► imgflip caption_image
                                        │             │                    (или локальный рендер @napi-rs/canvas)
                                        │             └─ mode=library (M5) ──► embedding + pgvector поиск
                                        │
                                        ├─ картинка ──► Supabase Storage (bucket memes, public)
                                        └─ записи ──► Supabase Postgres
[Приложение] ◄── image_url, top_text, bottom_text, reason ──
```

Ключевые решения:

- **TypeScript везде** (мобильное приложение, API, общие схемы). Один язык — меньше контекста для агента.
- **Supabase как managed-бэкенд**: Postgres (+pgvector), Storage, Auth. Никакого самописного CRUD-слоя поверх чужих библиотек.
- **Все внешние API — через клиенты-обёртки** в `apps/api/src/clients` с моками в тестах. Бизнес-логика никогда не вызывает fetch напрямую.
- **Мем собирается двумя способами**: `imgflip caption_image` (латиница) или локальный рендер `@napi-rs/canvas` (кириллица и фолбэк). Итоговая картинка всегда кладётся в Storage — приложение получает URL, не бинарный файл.

## 2. Стек и версии

| Слой | Технология | Примечание |
|---|---|---|
| Монорепо | pnpm workspaces | pnpm 9+, Node 20 LTS |
| Язык | TypeScript strict | без `any`, только `unknown` + zod |
| Приложение | Expo (React Native, expo-router) | SDK 52+; запись аудио — expo-av/expo-audio |
| API | Hono на Node 20 | pino-логгер, zod-валидация |
| Схемы контракта | zod | в `packages/shared`, используются и API, и приложением |
| БД | Supabase Postgres + pgvector | миграции — SQL-файлы в `supabase/migrations` |
| Файлы | Supabase Storage | buckets: `memes` (public), `audio` (private) |
| Auth | Supabase Auth (анонимный вход) | подключается в M4 |
| LLM/ASR/embeddings | OpenAI SDK | `baseURL` конфигурируемый — совместимо с DeepSeek/GLM |
| Шаблоны | imgflip API | `get_memes`, `caption_image` |
| Рендер | @napi-rs/canvas | шрифт Inter Bold (есть кириллица) из `apps/api/assets/fonts` |
| Тесты | vitest | моки внешних API через msw/nock |

## 3. Структура монорепо

```
meme-match/
├─ README.md  AGENTS.md  TASKS.md  docs/
├─ apps/
│  ├─ api/
│  │  ├─ assets/fonts/            # Inter-Bold.ttf (коммитится)
│  │  └─ src/
│  │     ├─ routes/               # health.ts, meme.ts, voice.ts, feedback.ts
│  │     ├─ clients/              # openai.ts, imgflip.ts, supabase.ts, render.ts
│  │     ├─ core/                 # pipeline.ts, moderation.ts, rate-limit.ts
│  │     ├─ __fixtures__/         # situations.json (золотой набор для промптов)
│  │     └─ index.ts
│  └─ mobile/
│     └─ app/                     # chat.tsx, history.tsx, favorites.tsx (expo-router)
│     └─ src/
│        ├─ api/                  # клиент API на fetch + zod-парсинг ответа
│        ├─ i18n/ru.ts            # все строки UI только здесь
│        └─ components/
├─ packages/shared/src/           # zod-схемы: MemeRequest, MemeResponse, LlmJson ...
├─ supabase/migrations/           # 0001_init.sql ...
└─ .github/workflows/ci.yml
```

## 4. Контракты API

Все запросы/ответы — JSON (кроме voice: multipart). Валидация — zod-схемы из `packages/shared`. Ошибки:

```json
{ "error": { "code": "validation_error", "message": "Строка понятным языком" } }
```

Коды: 400 валидация · 422 отказ модерации · 429 лимит · 500 внутренняя ошибка.

### POST /api/meme

Заголовки: `X-Device-Id: <uuid>` (MVP). С M4 — дополнительно `Authorization: Bearer <supabase-jwt>`.

```json
// запрос
{ "text": "начальник спрашивает, почему отчёт не готов, хотя дедлайн завтра" }
```

```json
// ответ 200
{
  "result_id": "8b1a...-uuid",
  "image_url": "https://<supabase>/storage/v1/object/public/memes/r_8b1a.png",
  "top_text": "Отчёт к вечеру",
  "bottom_text": "Вечер наступил три дня назад",
  "reason": "Классический Drake: правильный путь против паники дедлайна",
  "source": "imgflip",
  "transcript": null,
  "latency_ms": 4300
}
```

```json
// ответ 422 — отказ модерации
{ "refused": true, "message": "Не смогу помочь с такой ситуацией — давай что-нибудь другое." }
```

### POST /api/meme/voice

multipart/form-data, поле `audio` (m4a/webm/wav, до 60 секунд, до 5 МБ). Пайплайн: Whisper → текст → далее как `/api/meme`. В ответе `transcript` содержит распознанный текст; при пустом транскрипте — 400 с кодом `empty_transcript`.

### POST /api/feedback

```json
{ "result_id": "uuid", "kind": "like" }
```

`kind` ∈ `like | dislike | regenerate`. Ответ 204. Ошибки валидации — 400.

### GET /api/health

`{ "ok": true, "version": "0.1.0" }` — без проверки внешних сервисов.

## 5. Схема БД (миграция `0001_init.sql`)

Применяется командой `supabase db push` (или через SQL-редактор Supabase). В проекте Supabase существует схема `auth` с таблицей `auth.users`.

```sql
create extension if not exists vector;

create table templates (
  id uuid primary key default gen_random_uuid(),
  imgflip_id text unique,
  name text not null,
  image_url text not null,
  width int,
  height int,
  box_count int not null default 2,
  created_at timestamptz not null default now()
);

create table situations (
  id uuid primary key default gen_random_uuid(),
  device_id text,
  user_id uuid references auth.users(id) on delete set null,
  input_text text,
  audio_url text,
  created_at timestamptz not null default now()
);
create index situations_device_idx on situations (device_id, created_at desc);

create table meme_results (
  id uuid primary key default gen_random_uuid(),
  situation_id uuid not null references situations(id) on delete cascade,
  source text not null check (source in ('imgflip', 'library', 'canvas')),
  template_id uuid references templates(id),
  library_meme_id uuid,
  top_text text,
  bottom_text text,
  image_url text not null,
  llm_raw jsonb,
  latency_ms int,
  created_at timestamptz not null default now()
);
create index meme_results_situation_idx on meme_results (situation_id);

create table feedback (
  id uuid primary key default gen_random_uuid(),
  result_id uuid not null references meme_results(id) on delete cascade,
  device_id text,
  kind text not null check (kind in ('like', 'dislike', 'regenerate')),
  created_at timestamptz not null default now()
);

-- библиотека готовых мемов (M5)
create table memes (
  id uuid primary key default gen_random_uuid(),
  image_url text not null,
  caption text,
  description text not null,          -- «когда подходит», текст для эмбеддинга
  tags text[] not null default '{}',
  embedding vector(1536),             -- text-embedding-3-small
  source_url text,
  created_at timestamptz not null default now()
);
create index memes_embedding_idx on memes using hnsw (embedding vector_cosine_ops);

create table moderation_logs (
  id uuid primary key default gen_random_uuid(),
  device_id text,
  input_text text,
  verdict text not null,              -- 'blocked_regex' | 'blocked_llm' | 'allowed'
  created_at timestamptz not null default now()
);
```

## 6. Пайплайн генерации мема (`apps/api/src/core/pipeline.ts`)

1. Валидация запроса (zod) → rate limit (по `X-Device-Id`, по умолчанию 20 запросов/час, in-memory Map до M6).
2. Превременная модерация: regex-блок-лист (словарь в `core/moderation.ts`) → `blocked_regex`, ответ 422.
3. Запись `situation`.
4. LLM-вызов: системный промпт из `docs/PROMPTS.md`, structured output (JSON Schema, strict). Zod-парсинг `LlmJson`; при невалидном JSON — один повтор с текстом ошибки валидации; при повторном провале — 500.
5. Если `safe=false` → 422 с `refusal_message`, запись в `moderation_logs` (`blocked_llm`).
6. `mode=template`: выбрать шаблон — точное совпадение по кэшу `get_memes` по `template_query`; если не найден, второй LLM-выбор из списка топ-100 шаблонов; если и это не помогло — шаблон `two-buttons` (безопасный дефолт).
7. Рендер: если подписи содержат символы вне латиницы **или** imgflip недоступен → локальный рендер `@napi-rs/canvas` (шаблон скачивается по URL из кэша, текст: белый с чёрной обводкой 3px, автоподбор кегля, максимум 2 строки на бокс). Иначе — `imgflip caption_image`. `source` = `imgflip` или `canvas`.
8. `mode=library` (M5): embedding `library_query` → поиск top-1 по косинусу; порог 0.72, ниже — откат к шагу 6. `source` = `library`.
9. Загрузка картинки в bucket `memes` (public), запись `meme_result` (`llm_raw` — полный JSON модели, `latency_ms`).
10. Ответ по контракту раздела 4.

Бюджет латентности (цели): Whisper ≤ 2 c · LLM ≤ 3 c · рендер ≤ 2 c · Storage+БД ≤ 1 c · итого p95 ≤ 10 c.

## 7. Интеграции

### OpenAI SDK (провайдер заменяемый)

- `baseURL` и модели — из env (`OPENAI_BASE_URL`, `LLM_MODEL`, `WHISPER_MODEL`, `EMBEDDING_MODEL`). Дефолты: `gpt-4o-mini`, `whisper-1`, `text-embedding-3-small`.
- LLM: `chat.completions.create` с `response_format: json_schema` (strict). Для провайдеров без строгих схем — `json_object` + zod-парсинг (клиент обязан поддерживать оба режима).
- Whisper: `audio.transcriptions.create`, параметр `language: "ru"`, формат json. Лимит входа — 25 МБ; мы ограничиваем запись 60 секундами (~1 МБ m4a).
- Embeddings (M5): `text-embedding-3-small`, размерность 1536, вектор и для описания мема, и для запроса.

### imgflip

- `GET https://api.imgflip.com/get_memes` — топ-100 шаблонов. Кэш 24 ч в памяти; при первом успешном ответе синхронизировать таблицу `templates`.
- `POST https://api.imgflip.com/caption_image` — username/password из env, `template_id`, `text0`, `text1`.
- Лимиты бесплатного тарифа со временем меняются: клиент обязан корректно обрабатывать 4xx/5xx и откатываться на локальный рендер. Условия проверить до M6.

### Supabase Storage

- `memes` (public): итоговые картинки, имя файла `r_<result_id>.png`.
- `audio` (private): входное аудио, имя `<situation_id>.m4a`; удалять сразу после успешной транскрипции, хранить только при ошибке пайплайна (для диагностики, чистка через 7 дней).

## 8. Модерация и безопасность

- Два слоя: regex-блок-лист до LLM (дёшево и мгновенно) + флаг `safe` от LLM (контекст).
- Каждое решение логируется в `moderation_logs` (вход — первые 80 символов).
- Rate limit: `RATE_LIMIT_PER_HOUR` на device_id; при превышении 429.
- Секреты — только env; в логах маскировать ключи; тексты пользователей логировать фрагментом ≤ 80 символов.
- Приложение не отправляет ничего, кроме текста/аудио ситуации и device_id.

## 9. Конфигурация (`.env.example`)

```dotenv
PORT=8080
LOG_LEVEL=info

OPENAI_API_KEY=
OPENAI_BASE_URL=            # пусто = официальный OpenAI; для DeepSeek/GLM — их base URL
LLM_MODEL=gpt-4o-mini
WHISPER_MODEL=whisper-1
EMBEDDING_MODEL=text-embedding-3-small

IMGFLIP_USERNAME=
IMGFLIP_PASSWORD=

SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

RATE_LIMIT_PER_HOUR=20
```

## 10. Локальная разработка и деплой

- API: `pnpm dev:api` → `http://localhost:8080`. Проверка: `curl -X POST /api/meme -H 'X-Device-Id: test' -d '{"text":"..."}'`.
- Приложение: `pnpm dev:mobile` → Expo Go на телефоне (iOS/Android). API-адрес для устройства — через env `EXPO_PUBLIC_API_URL` (в локальной сети — IP машины, не localhost).
- Деплой API (M6): Railway/Fly.io, env-переменные в панели сервиса; health-check на `/api/health`.
- Мобильные сборки (M6): EAS Build (`eas build`), env-секреты через `eas secret`.

## 11. Тестирование

- Unit: клиенты `openai`/`imgflip`/`render` — на моках (msw/nock); pipeline — с подставными клиентами; валидация zod.
- Интеграционный smoke: `/api/meme` с мок-LLM возвращает 200 и кладёт записи в тестовую БД (тестовый Supabase-проект или docker-постгрес без pgvector-поиска).
- Золотой набор промптов: `apps/api/src/__fixtures__/situations.json` — 10 ситуаций с ожиданиями (валидный JSON, safe, режим). Прогон — ручной скрипт `pnpm prompts:eval` с реальным ключом (в CI не включать).
- DoD-условие: `pnpm lint && pnpm typecheck && pnpm test` — зелёные.

## 12. Карта соответствия PRD → реализация

| Требование PRD | Где реализуется |
|---|---|
| US-1 текст → мем | POST /api/meme, pipeline шаги 4–7 |
| US-2 голос | POST /api/meme/voice, Whisper |
| US-3 другой вариант | повторный POST /api/meme + кнопка в чате |
| US-4 шеринг/сохранение | Share API, expo-media-library (M4.3) |
| US-5 история | таблицы situations/meme_results, экран history (M4.2) |
| US-6 отказ | pipeline шаги 2 и 5, refusal-контракт |
| US-7 библиотека | таблица memes, pgvector, pipeline шаг 8 (M5) |
