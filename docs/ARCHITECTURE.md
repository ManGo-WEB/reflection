# Архитектура приложения Reflection

## Обзор

**Reflection** — веб-приложение для фиксации мыслей и событий за день, трекинга эмоций и проведения рефлексии. Целевая аудитория: люди 18–50 лет, стремящиеся к осознанному образу жизни.

Приложение доступно как веб-сайт и как PWA (Progressive Web App), работает в режиме полной приватности — записи видны только их автору.

---

## Технологический стек

| Слой | Технология | Обоснование |
|------|-----------|-------------|
| Фреймворк | **Next.js 15** (App Router) | SSR + API routes в одном проекте, нативная поддержка PWA, удобен для соло-разработчика |
| База данных | **PostgreSQL** | Реляционная модель хорошо подходит для структурированных записей, тегов, связей |
| ORM | **Prisma** | Типобезопасные запросы, удобные миграции |
| Аутентификация | **NextAuth.js v5** (Credentials provider) | Email + пароль, JWT-сессии |
| AI | **OpenAI SDK** (GPT-4o) | Анализ записей: паттерны, триггеры, причинно-следственные связи |
| UI | **Tailwind CSS** + **shadcn/ui** | Быстрая разработка, доступный дизайн-система |
| PWA | **next-pwa** | Сервис-воркер, оффлайн-режим, push-уведомления |
| Хэширование паролей | **bcryptjs** | Безопасное хранение паролей |
| Валидация | **Zod** | Валидация на сервере и клиенте |
| Состояние | **Zustand** | Лёгкое глобальное состояние (UI, фильтры) |
| Графики | **Recharts** | Визуализация динамики настроения и активности |
| Редактор | **TipTap** | Rich text / Markdown редактор с расширениями |
| Деплой | **Vercel** (Next.js) + **Railway** или **Supabase** (PostgreSQL) | Простой CI/CD, бесплатные тиры для старта |

---

## Архитектура системы

```
┌─────────────────────────────────────────────────────────┐
│                      Браузер / PWA                       │
│  Next.js App Router (RSC + Client Components)           │
│  Tailwind CSS · shadcn/ui · TipTap · Recharts           │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTP / fetch
┌───────────────────────▼─────────────────────────────────┐
│                 Next.js API Routes                       │
│  /api/auth  /api/entries  /api/ai  /api/stats  /api/tags │
│  NextAuth.js · Zod (validation) · Prisma (ORM)          │
└───────────────────────┬─────────────────────────────────┘
                        │
        ┌───────────────┴──────────────┐
        │                              │
┌───────▼────────┐           ┌─────────▼───────┐
│  PostgreSQL    │           │   OpenAI API     │
│  (Railway /    │           │   (GPT-4o)       │
│   Supabase)    │           └─────────────────┘
└────────────────┘
```

---

## Структура проекта

```
reflection/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   └── register/
│   │       └── page.tsx
│   ├── (app)/
│   │   ├── layout.tsx           # Sidebar + nav, требует сессии
│   │   ├── dashboard/
│   │   │   └── page.tsx         # Главная: стрик, последние записи, mood-неделя
│   │   ├── entries/
│   │   │   ├── page.tsx         # Список всех записей с фильтрами
│   │   │   ├── new/
│   │   │   │   └── page.tsx     # Редактор новой записи
│   │   │   └── [id]/
│   │   │       └── page.tsx     # Просмотр записи + AI-анализ
│   │   ├── stats/
│   │   │   └── page.tsx         # Статистика и графики
│   │   └── settings/
│   │       └── page.tsx         # Профиль, промпты рефлексии
│   ├── api/
│   │   ├── auth/
│   │   │   └── [...nextauth]/
│   │   │       └── route.ts
│   │   ├── entries/
│   │   │   ├── route.ts         # GET (список) / POST (создать)
│   │   │   └── [id]/
│   │   │       └── route.ts     # GET / PATCH / DELETE
│   │   ├── ai/
│   │   │   └── analyze/
│   │   │       └── route.ts     # POST: запрос анализа записи
│   │   ├── tags/
│   │   │   └── route.ts         # GET / POST
│   │   └── stats/
│   │       └── route.ts         # GET: агрегированные данные
│   ├── layout.tsx               # Root layout, PWA meta, fonts
│   └── globals.css
├── components/
│   ├── ui/                      # shadcn/ui компоненты
│   ├── editor/
│   │   ├── EntryEditor.tsx      # TipTap редактор
│   │   └── GuidedPrompts.tsx    # Структурированные вопросы
│   ├── entries/
│   │   ├── EntryCard.tsx
│   │   ├── EntryList.tsx
│   │   └── MoodSlider.tsx
│   ├── stats/
│   │   ├── MoodChart.tsx        # Recharts: линейный график настроения
│   │   ├── TagsCloud.tsx        # Облако тегов
│   │   └── ActivityHeatmap.tsx  # Тепловая карта активности
│   ├── ai/
│   │   └── AIInsightCard.tsx    # Карточка с AI-анализом
│   └── layout/
│       ├── Sidebar.tsx
│       └── TopBar.tsx
├── lib/
│   ├── prisma.ts                # Prisma client singleton
│   ├── auth.ts                  # NextAuth конфигурация
│   ├── openai.ts                # OpenAI client + промпты
│   └── validations.ts           # Zod-схемы
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── public/
│   ├── manifest.json            # PWA manifest
│   ├── sw.js                    # Service worker (генерируется next-pwa)
│   └── icons/                   # PWA иконки (192x192, 512x512)
├── docs/
│   └── ARCHITECTURE.md
├── next.config.ts
├── tailwind.config.ts
└── package.json
```

---

## Схема базы данных

```prisma
// prisma/schema.prisma

model User {
  id           String    @id @default(cuid())
  email        String    @unique
  passwordHash String
  name         String?
  createdAt    DateTime  @default(now())
  updatedAt    DateTime  @updatedAt

  entries      Entry[]
  tags         Tag[]
}

model Entry {
  id        String      @id @default(cuid())
  userId    String
  user      User        @relation(fields: [userId], references: [id], onDelete: Cascade)

  date      DateTime    @default(now())  // дата записи (день)
  content   String      // Markdown / rich text
  mood      Int?        // 1–10, nullable
  type      EntryType   @default(FREE)

  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt

  tags      EntryTag[]
  insight   AIInsight?
}

enum EntryType {
  FREE     // свободный текст
  GUIDED   // ответы на структурированные вопросы
}

model Tag {
  id      String     @id @default(cuid())
  name    String
  userId  String
  user    User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  entries EntryTag[]

  @@unique([name, userId])
}

model EntryTag {
  entryId String
  tagId   String
  entry   Entry  @relation(fields: [entryId], references: [id], onDelete: Cascade)
  tag     Tag    @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@id([entryId, tagId])
}

model AIInsight {
  id         String   @id @default(cuid())
  entryId    String   @unique
  entry      Entry    @relation(fields: [entryId], references: [id], onDelete: Cascade)

  summary    String   // краткое резюме записи
  patterns   String   // выявленные паттерны и триггеры
  causality  String   // причинно-следственные связи
  model      String   // версия модели (для трассировки)

  createdAt  DateTime @default(now())
}

model ReflectionPrompt {
  id         String      @id @default(cuid())
  text       String
  timeOfDay  TimeOfDay
  isActive   Boolean     @default(true)
  order      Int         @default(0)
}

enum TimeOfDay {
  MORNING
  EVENING
  ANY
}
```

---

## API Routes

### Записи

| Метод | Путь | Описание |
|-------|------|---------|
| `GET` | `/api/entries` | Список записей пользователя (с пагинацией, фильтрами по дате/тегу/mood) |
| `POST` | `/api/entries` | Создать запись |
| `GET` | `/api/entries/:id` | Получить запись по ID |
| `PATCH` | `/api/entries/:id` | Обновить запись |
| `DELETE` | `/api/entries/:id` | Удалить запись |

### AI

| Метод | Путь | Описание |
|-------|------|---------|
| `POST` | `/api/ai/analyze` | Запросить AI-анализ для записи. Если `AIInsight` уже существует — возвращает кэш |

### Теги

| Метод | Путь | Описание |
|-------|------|---------|
| `GET` | `/api/tags` | Список тегов пользователя |
| `POST` | `/api/tags` | Создать тег |

### Статистика

| Метод | Путь | Описание |
|-------|------|---------|
| `GET` | `/api/stats` | Агрегированные данные: динамика mood, топ тегов, стрик, кол-во записей по дням |

---

## AI-интеграция

### Поток

```
Пользователь открывает /entries/[id]
       │
       ▼
Клиент проверяет: есть ли AIInsight в данных записи?
       │
  Нет ──► POST /api/ai/analyze { entryId }
               │
               ▼
         Загрузить Entry из БД
               │
               ▼
         Отправить в OpenAI (GPT-4o)
         с системным промптом рефлексии
               │
               ▼
         Сохранить AIInsight в БД
               │
               ▼
         Вернуть { summary, patterns, causality }
       │
  Есть ──► Показать AIInsightCard сразу
```

### Системный промпт (шаблон)

```
Ты — инструмент рефлексии. Твоя задача — помочь пользователю лучше понять себя.
Проанализируй дневниковую запись и верни JSON с тремя полями:
- summary: краткое нейтральное резюме (2–3 предложения)
- patterns: выявленные эмоциональные паттерны и триггеры
- causality: причинно-следственные связи между событиями и реакциями

Отвечай на том же языке, что и запись. Будь конкретен, избегай банальностей.
```

---

## PWA

- `public/manifest.json` — название, иконки, `display: standalone`, `theme_color`
- `next-pwa` конфигурируется в `next.config.ts`, генерирует `sw.js`
- Стратегия кэширования: `StaleWhileRevalidate` для страниц, `CacheFirst` для статики
- **Push-уведомления**: вечернее напоминание (20:00) написать запись — через Web Push API и браузерные разрешения. Время настраивается в `/settings`

---

## Безопасность и приватность

- Все API routes проверяют сессию через `auth()` из NextAuth — неавторизованные запросы получают `401`
- Каждый запрос к данным фильтруется по `userId` из сессии (пользователь не может получить чужие записи)
- Пароли хэшируются через `bcryptjs` (salt rounds: 12) — в БД хранится только хэш
- JWT-токены с коротким временем жизни + refresh через NextAuth
- Валидация входящих данных через Zod на всех API routes
- Переменные окружения (`.env.local`): `DATABASE_URL`, `NEXTAUTH_SECRET`, `OPENAI_API_KEY`
- Нет публичных записей — приватная модель данных по умолчанию

---

## Переменные окружения

```env
# .env.local
DATABASE_URL="postgresql://..."
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="..."          # openssl rand -base64 32
OPENAI_API_KEY="sk-..."
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

---

## Ключевые пользовательские потоки

### 1. Создание записи

```
/dashboard → "Новая запись"
    │
    ▼
/entries/new
  ├── Выбор типа: свободный текст / guided
  ├── TipTap редактор (markdown)
  ├── Guided-вопросы (если выбраны): утренние или вечерние промпты
  ├── Mood-слайдер (1–10)
  ├── Выбор / создание тегов
  └── Сохранить → POST /api/entries → редирект на /entries/[id]
```

### 2. Рефлексия с AI

```
/entries/[id]
  ├── Показать содержимое записи
  ├── Блок AI-анализа:
  │     ├── Если AIInsight есть → показать сразу
  │     └── Если нет → кнопка "Проанализировать"
  │           └── POST /api/ai/analyze → стрим или polling → AIInsightCard
  └── Редактировать / удалить
```

### 3. Статистика

```
/stats
  ├── MoodChart: линейный график за 30/90 дней
  ├── ActivityHeatmap: GitHub-style тепловая карта
  ├── TagsCloud: частота использования тегов
  └── Стрик: текущий и максимальный
```

---

## Версии и дорожная карта

### v1.0 (MVP)
- [x] Аутентификация (email + пароль)
- [x] Создание/редактирование/удаление записей
- [x] Mood-трекер
- [x] Теги
- [x] AI-анализ записей
- [x] Базовая статистика
- [x] PWA (установка, оффлайн)

### v1.1
- [ ] Guided-промпты (утро/вечер) с настройкой
- [ ] Push-уведомления
- [ ] Экспорт данных (JSON / PDF)
- [ ] Полнотекстовый поиск по записям

### v2.0
- [ ] AI-чат по истории записей ("что меня беспокоит чаще всего?")
- [ ] Недельные / месячные AI-дайджесты
- [ ] Темы оформления
