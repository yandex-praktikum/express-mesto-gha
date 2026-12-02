[![Tests](../../actions/workflows/tests-13-sprint.yml/badge.svg)](../../actions/workflows/tests-13-sprint.yml) [![Tests](../../actions/workflows/tests-14-sprint.yml/badge.svg)](../../actions/workflows/tests-14-sprint.yml)
# Проект Mesto фронтенд + бэкенд


## Директории

`/routes` — папка с файлами роутера  
`/controllers` — папка с файлами контроллеров пользователя и карточки   
`/models` — папка с файлами описания схем пользователя и карточки  
  
Остальные директории вспомогательные, создаются при необходимости разработчиком

## Запуск проекта

`npm run start` — запускает сервер   
`npm run dev` — запускает сервер с hot-reload

## Проверка API

Запустите backend и отдельную тестовую MongoDB. В другой папке:

```bash
git clone https://git.sourcecraft.dev/practicum/web-autotest-public.git
cd web-autotest-public
MESTO_STAGE=13 BASE_URL=http://localhost:3000/ bash api/run.sh
```

Нужен Node.js 18 или новее. Для задания с регистрацией используйте `MESTO_STAGE=14`; для первого этапа подготовьте тестового пользователя по ТЗ. Проверки создают пользователей и карточки; после прогона пересоздайте тестовую базу.
