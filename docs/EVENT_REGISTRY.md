# SANCHEZ LIVE Q&A — реестр мероприятий и сценариев

> **Код Роста · действующая контрольная точка 30.11.2026, 23:48 МСК.** 3–4 декабря, Москва; 24 блока (17+7), 11 Q&A-комнат (8+3), 13 service без room_id, current-only, ручной приём. Read-back `2026-11-30T20:48:51.376176+00:00`: 24/11, current program/room, intake, moderation, questions, votes и пересечения времени = 0. Кибердом: 137 (14:00–15:30, без Q&A), 133→47 (15:30–17:00), 138 (17:00–18:00, без Q&A). Guard действует, #105 закрыт без merge, provisioning не повторять. Event Guide #36/#37 приняты, Vercel #37 READY; Timeweb финальный SHA не подтверждён. Эксплуатационная заморозка, остаются QR, сеть, Auth, Realtime и часы на площадке; полный CI/структурный rollback не подтверждены. [Единый статус](https://github.com/sanchezibnalehandro-dev/sanchez-event-guide/blob/main/docs/PROJECT_STATE.md) · [Памятка](https://github.com/sanchezibnalehandro-dev/sanchez-event-guide/blob/main/docs/KOD_ROSTA_RELEASE_RUNBOOK.md).

## Код Роста — финальная конфигурация (30.11.2026)

Основной гостевой вход: https://kodrosta2026.ru/ ; оператор https://kodrosta2026.ru/admin.html ; часы https://kodrosta2026.ru/clock.html . ModeratorLive: https://qna.sanchez-ai.ru/mod-auth.html?event=kod-rosta-2026 ; резерв https://sanchez-live-qna.vercel.app/mod-auth.html?event=kod-rosta-2026 . Один существующий BLACK_Q_A, не создавать копию.

| МСК | Блок программы → Q&A room |
| --- | --- |
| 03.12 10:10 | 117→42 |
| 03.12 10:30 | 118→38 |
| 03.12 11:45 | 120→39 |
| 03.12 13:30 | 122→43 |
| 03.12 14:00 | 123→40 |
| 03.12 15:45 | 125→41 |
| 03.12 17:00 | 134→44 |
| 03.12 18:00 | 135→54 |
| 04.12 10:00 | 130→45 |
| 04.12 11:30 | 131→46 (панель Финохина) |
| 04.12 15:30 | 133→47 (Кибердом, до 17:00) |

Остальные 13 блоков service без room_id. В Кибердоме 137 (14:00–15:30, экскурсия) и 138 (17:00–18:00, свободное общение) — service без Q&A; комнату 47 открывать только для панели Финохина 15:30–17:00. Состав участников уточняется. В рабочие дни оператор управляет current/приёмом в Event Guide, ModeratorLive следует за текущей сессией; отдельный выбор комнаты для просмотра не запускает эфир. Гостевой Mobile First #32 не меняет Q&A-контракты. Перед началом и после остановки сверять live-состояние; read-back 30.11 23:48 МСК подтвердил отсутствие current/intake, moderation, вопросов и голосов. Сохранены 4 исходные комнаты; контрольные суммы вопросов и голосов других событий совпали. Guard защищает расписание от legacy writer. В production не повторять provisioning, не переоткрывать комнаты и не менять историю ради тестов. Полного backup и проверенного структурного восстановления нет. Локальная приёмка 22 связей не является боевой приёмкой целевой 11-room конфигурации.



Обновлено: **2026-11-30 (МСК)**; строка Код Роста и её маршруты актуализированы отдельно. Статусы прошлых событий ниже остаются датированными снимками 25.10. Тип: **карта конфигураций и статусов**, не протокол проверки всех публичных страниц и не инструкция по изменению live-состояния.

**Post-event уточнение по ELINA 28 на 01.11.2026:** [технический итог](events/ELINA28_POST_EVENT_2026-11-01.md) — событие состоялось, фактически 4 группы, опрос `closed`, сохранено 12 голосов. Таблица ниже по-прежнему описывает **этап на 25.10**, а не состояние после проведения. Не смешивать исторические snapshots с live Supabase.

## 1. Граница продукта

**Один производственный продукт:** `sanchez-live-qna` (GitHub `main`), основной frontend `https://qna.sanchez-ai.ru` на Timeweb, резервный frontend `https://sanchez-live-qna.vercel.app`, **один существующий** Supabase `BLACK_Q_A` (`xofydbxnficxmiyncygq`). Разные темы, мероприятия и специальные страницы — **не отдельные копии приложения**.

- `speaker` и `panel` — режимы **комнаты** Q&A, не отдельные приложения.
- `event_key` объединяет комнаты одного Q&A-события; `slug` обозначает конкретную комнату. Отдельная комната может иметь `event_key = null`.
- Program v2 — существующий ограниченный событийный слой Q&A, не разрешение на разработку универсальной event-платформы.
- Audience Choice для ELINA — **специальная механика голосования**, использующая две дополнительные таблицы в том же Supabase; она не заменяет голосование за Q&A-вопросы и не создаёт второй Q&A-продукт.
- Оформление выбирается маршрутом в `brand.js` и стилями `brands/`. INNOSTAGE использует самостоятельный HTML-макет, а не preset Q&A.
- Флаги текущей сессии, открытого приёма и статуса опроса изменяемы; их читают **в Supabase в момент работы**, не из этого реестра.

## 2. Реестр

| Сценарий | Когда и назначение | Реальная техническая сущность | Этап на 25.10.2026 |
| --- | --- | --- | --- |
| **SANCHEZ / базовый, синий** | Универсальный одиночный Q&A со спикерами | Standalone `room=sanchez-live`; режим `speaker`; `event_key = null`; оформление SANCHEZ | Рабочий базовый контур в общем продукте |
| **TASIGO ESG** | Форум **08.10.2026**, состоялся | `event=tasigo-esg-2026`; четыре Q&A-комнаты (`panel`); оформление TASIGO; Program v2 | Проведённое мероприятие; конфигурация сохранена для истории/референса, **не обязательно закрыта технически** |
| **ELINA / IT Park Global Startup Accelerator** | Международная программа **28.10.2026** | `event=elina-28-2026`; Q&A `room=elina-28-session` (`panel`); 7 блоков Program v2; отдельный Audience Choice | Код и база созданы, английские гостевые экраны выпущены; физическая полная репетиция iPhone/Android и финальные публичные сведения не подтверждены этим реестром |
| **KDW / сессия Андрея Финохина** | **30.10.2026**, программный слот в БД **14:30–16:00 МСК** | `event=kdw-2026-finokhin`; `room=kdw-2026-finokhin` (`panel`); KDW preset; страница участников | В БД настроены сессия и участники; обновления страницы участников в `main`; полный сценарный smoke-test на реальных устройствах не подтверждён |
| **КОД РОСТА — 2026** | 03–04.12.2026, Москва, гостевой гид и управление программой в отдельном `sanchez-event-guide` | `event=kod-rosta-2026`; 11 связанных Q&A-комнат и 24 блока в существующем BLACK_Q_A (read-back 30.11 23:48 МСК), режим `panel`; зелёно-лаймовая тема **только для этого маршрута модератора** | Guest Guide и оператор в отдельном репозитории; модератор использует штатный `mod-auth.html` без копии функциональности |
| **INNOSTAGE / закрытый вечер** | **29.10.2026**, вечер «Закрытый клуб INNOSTAGE» | **`/innostage.html`**, отдельная статическая гостевая страница с переходами в Scramble и Telegram | Макет страницы опубликован в `main`; в разделе программы ещё заглушка «Скоро опубликуем»; итоговый тайминг в ней отсутствует |

**Критическая граница INNOSTAGE:** вечер **29 октября НЕ является ещё одной Q&A-комнатой**. Для него не создавался отдельный `qna_rooms` и не подтверждён Q&A `event_key`. Страница `innostage.html` не является `welcome.html?event=...` и **не имеет потока вопросов, голосования за вопросы или окна модератора**. Scramble — внешняя по отношению к этому репозиторию игра, ссылка на неё находится на странице. Не придумывать `event_key=innostage-...` и не направлять туда гостевые Q&A-ссылки.

**Не смешивать даты:** стендовые активности INNOSTAGE на KDW **30 октября** и закрытый вечер INNOSTAGE **29 октября** — разные организационные сценарии. В этом реестре выделена именно гостевая страница вечера. Наличие стендовых выступлений **не означает**, что под них создана дополнительная Q&A-комната или самостоятельное приложение.

## 3. Подтверждённые ключи, комнаты и входы

| Сценарий | Гостевой вход / путь в репозитории | Операторский вход |
| --- | --- | --- |
| SANCHEZ | `/ask.html?room=sanchez-live` | `/admin-auth.html?room=sanchez-live`, `/mod-auth.html?room=sanchez-live` |
| TASIGO | `/welcome.html?event=tasigo-esg-2026`, Q&A `/ask.html?event=tasigo-esg-2026` | `/mod-auth.html?event=tasigo-esg-2026`; Admin — `?room=<точный slug>` |
| ELINA 28 | `/welcome.html?event=elina-28-2026`; Q&A `/ask.html?event=elina-28-2026`; Audience Choice `audience-vote.html` через гостевой путь | `/admin-auth.html?room=elina-28-session`; Moderator — `/mod-auth.html?event=elina-28-2026` |
| KDW / Финохин | `/welcome.html?event=kdw-2026-finokhin`; Q&A `/ask.html?event=kdw-2026-finokhin`; участники `/participants.html?event=kdw-2026-finokhin` | `/admin-auth.html?room=kdw-2026-finokhin`; Moderator — `/mod-auth.html?event=kdw-2026-finokhin` |
| КОД РОСТА 2026 | Гид/вопросы внутри `https://kodrosta2026.ru/` (работает со слов владельца 29.11); Vercel — резерв. ModeratorLive Q&A backend общий | Оператор программы: `https://kodrosta2026.ru/admin.html` (требует проверки Auth); модератор: `/mod-auth.html?event=kod-rosta-2026` (тема `brands/kod-rosta-2026.css`) |
| INNOSTAGE 29 | `/innostage.html` (статическая страница) | Операторского Q&A-входа для этой страницы нет |

Это **формы маршрутов по исходному коду**, а не подтверждение доступности каждого URL на Timeweb с физического устройства. Для гостевых QR Q&A канонический origin — `https://qna.sanchez-ai.ru`; его не подменять Vercel-origin. Для INNOSTAGE фактическую выдачу/сканирование ссылки проверять отдельно.

**Комнаты TASIGO:** `tasigo-esg-plenary`, `tasigo-esg-business`, `tasigo-esg-game`, `tasigo-esg-hoteliers` (все `panel`). Это **четыре сессии одного события**, а не четыре версии приложения.

**Технический ключ `elina-28-rehearsal`** встречается в оформлении и отдельном репетиционном опросе (`draft` на момент проверки), но **полноценное Q&A-событие/комната под этим ключом в `qna_rooms` не подтверждены**. Не выдавать этот ключ за дополнительное готовое мероприятие.

## 4. Непостоянное состояние: датированная проверка 25.10.2026

Ниже результат чтения **production Supabase** при составлении реестра. Это **не предписание менять флаги**:

- Базовый SANCHEZ: приём вопросов закрыт.
- TASIGO: текущая `tasigo-esg-game`, приём вопросов открыт, **несмотря на прошедшую дату**. Не маркировать базу как архивированную без отдельного действия оператора.
- ELINA: Q&A `elina-28-session` не текущая, приём закрыт; основной Audience Choice `closed`, репетиционный `draft`. Датированная запись 18.10 о `OPEN` **уже не соответствует базе**.
- KDW / Финохин: комната текущая, приём вопросов открыт; это может быть подготовка/тест, а не начало мероприятия.
- INNOSTAGE: Q&A-флагов нет, поскольку это статическая страница, а не room/event.

Текущий блок **Program v2** и текущая **Q&A-сессия** — разные сущности. У ELINA может быть выбран `service`-блок программы при нуле текущих Q&A-комнат. Переключение программы/текущей Q&A-сессии допускается только явным операторским действием; выбор комнаты для редактирования не активирует эфир.

**Исторический read-only срез 29.11 (до выпуска; не действующая конфигурация):** **КОД РОСТА · read-only 29.11:** 22 блока, комнаты 38–41 `panel`, все current/intake/moderation=false, 0 Program-current; панель Андрея 04.12 11:30–12:45 — блок 131 без room_id. Отдельная Q&A-сессия для панели принята владельцем, не создана. Уточнение владельца: вопросы только текущему блоку, без адресации прошлым/будущим сессиям; исследуется расширение Q&A на выступления и активности, включая Кибердом, с сохранением current-only: [аудит Event Guide](https://github.com/sanchezibnalehandro-dev/sanchez-event-guide/blob/docs/kod-rosta-qna-audit-20261129/docs/audit/QNA_CONTINUOUS_20261129.md). Никаких изменений runtime или других мероприятий. V2 контент и визуал приняты в Preview PR #28 Event Guide, ещё не merged и не опубликованы в БД.

**КОД РОСТА:** оформление ModeratorLive выбирается по точному `event=kod-rosta-2026` или slug комнаты с префиксом `kod-rosta-2026-`. Синие и другие событийные темы остаются прежними. Содержание программы, гостевые страницы, редактирование времени и другой Event Guide UI живут отдельно в `sanchez-event-guide`. Это изменение темы не активирует Q&A-сессию и не открывает приём вопросов.

## 5. Где проверять факты и что не смешивать

1. **Текущий код, оформление и маршрут:** GitHub `main`, прежде всего `brand.js`, `brands/`, `welcome.html`, `ask.html`, `program.html`, `participants.html`, `innostage.html`.
2. **Фактические комнаты, программа, переключатели и опросы:** production Supabase `xofydbxnficxmiyncygq`; технические SQL-снимки `schema.sql` / `RLS-auth-next.sql` сверять с production при DB-задачах.
3. **Фактически размещённый frontend:** Timeweb для канонического `qna.sanchez-ai.ru`; Vercel — резерв. Состояние Timeweb не выводить только из GitHub `main`.
4. **Программа, имена, время, постановка:** согласованные файлы и сообщения организатора конкретного мероприятия. БД может содержать тестовое расписание.
5. **Принятые архитектурные ограничения:** `ARCHITECTURE_DECISIONS`, `LIVE_EVENT_MODEL`, `SUPABASE_RUNTIME_CONTRACT` и инструкции ChatGPT Project. Датированные `PROJECT_STATE` и release notes — снимки, не live-статусы.
6. **ELINA Audience Choice:** `docs/decisions/2026-10-18-audience-choice-no-self-vote.md`; **запрет самоголосования** действует. Старые MASTER и PDF с разрешённым самоголосованием — только архив.

Этот файл — **одна карта**, а не второй MASTER каждого мероприятия. Его дополняют только при появлении подтверждённого мероприятия, другой конфигурации или изменении границы сценария; ежедневные флаги не превращают в постоянные инструкции.

## 6. Непроверенное перед мероприятиями

- **ELINA 28:** окончательные названия команд/публичное время; физический прогон iPhone + Android; скан QR и действия оператора на основном Timeweb; намеренный текущий статус основного опроса.
- **KDW 30:** фактический guest/moderator/admin прогон; окончательный брендинг и сценарная готовность Финохина.
- **INNOSTAGE 29:** окончательная программа вместо заглушки; доступность `/innostage.html` и переходов Scramble/Telegram с гостевого телефона.
- **Общее:** технический контроль Timeweb после релизов и повышение существующего Supabase до Pro перед ожидаемой большой нагрузкой по ранее принятому решению.

Создание реестра **не меняет** параметры live, содержимое БД, даты, названия программ и ссылки на внешние приложения.

## Проверка 30.11.2026 (исторический этап; не выполнять как план)

Event Guide #28 (`63d1b1c`) независимо проверен: Node 175/175, browser smoke и PostgreSQL V2 publication PASS. Event Guide #30 (`b86c49c`): Node 179/179, browser smoke и реальная PostgreSQL 17.6 для 6 и затем 22 связей PASS. Отдельный кандидат legacy guard: `codex/kod-rosta-legacy-guard`; production не применён. Emergency stop проверен, структурный rollback с сохранением дополнительных event rooms блокируется save_v2. На момент этого промежуточного среза полная трёхэкранная браузерная репетиция ещё не была выполнена; завершена в следующем срезе ниже. Production остаётся неизменённым: не считать тестовые 22 комнаты live-состоянием.

## Завершение изолированной приёмки · 30.11.2026 (исторический этап; не выполнять как план)

Event Guide #30 `2b37254`, ModeratorLive #105 `4167490`: синхронная браузерная репетиция трёх реальных страниц через локальные API-адаптеры и PostgreSQL 17.6 завершена PASS для 22 связанных блоков с legacy guard; 8 контрольных состояний, 24 скриншота по отчёту, 0 ошибок JS в журнале. Внешние backend заблокированы; Auth/PostgREST/Realtime, физические устройства и сеть площадки не подтверждены. Новые коммиты добавляют тестовый runner, evidence и документацию; runtime и SQL guard относительно предыдущих проверенных кандидатов не изменены. Все PR остаются draft/unmerged. Production не изменён; последняя подтверждённая база: 22 блока, 4 комнаты, новый live-снимок нужен перед выпуском. [Release Runbook](https://github.com/sanchezibnalehandro-dev/sanchez-event-guide/blob/2b3725456bae872cf2d10f18430807149e3f2e72/docs/KOD_ROSTA_RELEASE_RUNBOOK.md).

Перед выпуском V2 явно перенести девять описаний из [V2_CONTENT_20261129.md](https://github.com/sanchezibnalehandro-dev/sanchez-event-guide/blob/63d1b1cb2a7aa1e8771b37162eb18162c6d9ac0b/docs/V2_CONTENT_20261129.md) в черновик Operator Hub: merge frontend сам по себе не меняет live-данные. Не публиковать до отдельного разрешения. #28 независим; #30 после #28 retarget на main, проверить diff; guard #105 до этапа 22, не применять автоматически. Решение владельца о риске отсутствия структурного отката требуется до первого provisioning; emergency stop его не заменяет. GitHub Actions #28/#30 на проверенных HEAD failure; Vercel success; #105 regression success. Причина последних failure независимо не подтверждена. Производственный выпуск и боевая репетиция — следующие этапы, не завершённые проверки.

## Kod Rosta — release checkpoint 30.11.2026 (исторический этап; не выполнять как план)

Fresh read-only BLACK_Q_A: 22 program IDs (115–136), four existing room links 118→38, 120→39, 123→40, 125→41; 0 current/open, 1 existing question and 0 votes; legacy guard not applied. Program, room and metadata rows match the tested #28 fixture exactly. The local 22-room rehearsal PASS is not production status. [Event Guide release runbook](https://github.com/sanchezibnalehandro-dev/sanchez-event-guide/blob/feat/kod-rosta-current-block-qna/docs/KOD_ROSTA_RELEASE_RUNBOOK.md) and [current handoff](https://github.com/sanchezibnalehandro-dev/sanchez-event-guide/blob/docs/kod-rosta-qna-audit-20261129/docs/HANDOFF.md) are authoritative for release order. Next: independent V2 #28 review/deploy/content read-back; then #30, six links, #105 guard, remaining twelve only after separate approvals and checks. Preserve current-only and other events. Emergency stop is not structural rollback. No production writes, merge or deploy. Auth/PostgREST/Realtime and physical/network acceptance pending.
