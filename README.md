# AI/SMM Website — Людмила Фадеева

Многостраничный сайт-портфолио/лендинг для AI-продюсера контента и GPT-агентов.

## О проекте

Сайт создан как frontend-only версия без backend и API-интеграций.

Основные страницы:
- Главная
- Услуги
- GPT-агенты
- Кейсы
- Блог
- Обо мне
- Контакты

## Технологии

- Next.js (App Router)
- React
- TypeScript
- Tailwind CSS v4
- Framer Motion
- shadcn/ui-style компоненты
- Lucide React

## Запуск локально

Требования:
- Node.js 20+ (рекомендуется LTS)
- npm 10+

Установка:

```bash
npm install
```

Запуск dev-сервера:

```bash
npm run dev
```

Открыть в браузере:
- `http://127.0.0.1:3000` (предпочтительно)
- `http://localhost:3000`

## Скрипты

- `npm run dev` — запуск в режиме разработки
- `npm run build` — production-сборка
- `npm run start` — запуск production-сборки
- `npm run lint` — проверка ESLint
- `npm run typecheck` — проверка TypeScript

## Структура проекта

- `app` — роуты и страницы
- `components` — UI и секционные компоненты
- `data` — mock-данные
- `lib` — утилиты
- `public` — статические файлы (фото, иконки)

## Контент и кастомизация

Основные тексты, карточки услуг, кейсы и категории блога находятся в:
- `data/site.ts`

Главная страница:
- `app/page.tsx`

## Статус

Текущая версия — рабочий frontend MVP:
- без авторизации
- без оплаты
- без подключения реальных API

## Лицензия

См. файл `LICENSE`.
