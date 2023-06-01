# В проекте используются технологии и сервисы

1. [Supabase](https://supabase.com) (как замена Google Firebase) - сервис с доступом к БД PostgreSQL, исполняемым функциям (Serverless Edge Functions) и хранилищу файлов (аналог AWS S3)
2. [Deno](https://deno.com/runtime) (аналог Node.js) - среда выполнения Serverless Edge Functions
3. [grammY](https://grammy.dev) - JS/TS-фреймворк для создания ботов в Telegram
4. [Next.js](https://nextjs.org) - frontend-фреймворк для создания веб-приложений
5. [Vercel](https://vercel.com/home) - сервис для публикации веб-приложений


## Useful links

* Test telegram bot: https://t.me/HelpmateRobot
* Deploy description: https://grammy.dev/hosting/supabase.html
* Supabase CLI setup: https://supabase.com/docs/guides/cli
* Migrations setup: https://supabase.com/docs/guides/getting-started/local-development
* Migrate DB: https://dev.to/sruhleder/how-to-migrate-supabase-databases-with-flyway-github-actions-2ani
* Telegram Web Apps for Bots: https://core.telegram.org/bots/webapps
* Initializing Web Apps https://core.telegram.org/bots/webapps#initializing-web-apps
* Telegram Bot Web App Example: https://github.com/revenkroz/telegram-web-app-bot-example
* Telegram Web App with React and Next.js: https://dev.to/bitofuniverse/telegram-web-app-with-react-and-nextjs-440i
* Telegram Web App bot - разбор и аспекты безопасности: https://krasovs.ky/2022/06/14/telegram-web-apps.html
* Разработка веб-приложения в Telegram: https://selectel.ru/blog/tutorials/telegram-bot-like-internet-shop/

## Supabase project setup

* supabase login
* supabase link --project-ref cxopfnqvgblflivwrubv
* supabase secrets set --env-file ./.env
* supabase secrets list

### After supabase init goto:
https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/setWebhook?url=https://cxopfnqvgblflivwrubv.functions.supabase.co/helpmate-bot?secret=cxopfnqvgblflivwrubv

### Local check (need Deno installed):
deno run --allow-net --allow-read --allow-env ./supabase/functions/helpmate-bot/index.ts

