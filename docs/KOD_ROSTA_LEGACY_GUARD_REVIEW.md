# Kod Rosta legacy writer guard — отдельный кандидат

Production не изменён. SQL `KOD_ROSTA_LEGACY_GUARD_PENDING.sql` проверен только в изолированной PostgreSQL 17.6 с фактическими определениями BLACK_Q_A.

Проблема: при конверсии всех 22 блоков в session исчезает service-guard. Legacy writer делает расписание непрерывным: в тесте второй день сдвинулся на 03.12 22:00 МСК.

Решение: после event advisory lock отклонять точный `kod-rosta-2026` с существующим `PROGRAM_V2_REQUIRES_NEW_EDITOR`. Остальное тело функции, сигнатура и grants сохранены. Preflight сравнивает исходное определение функции, нормализуя только CRLF; drift и повторное применение запрещены.

Проверено: legacy rejection после 22 связей; Program v2 save продолжает работать; другие event keys и standalone не меняют поведение. Node ModeratorLive: 48/48. Полный PostgreSQL runner находится в Event Guide #30: `tests/current_block_postgres.py --guard-file <этот SQL>`.

Не применять автоматически и не снимать guard при 22 связях. Аварийная остановка Q&A не меняет структуру. Полный структурный откат с сохранением лишних event rooms блокируется штатным save_v2 и требует отдельного решения; удаление истории не допускается. Синхронная браузерная репетиция Event Guide / Operator Hub / ModeratorLive на изолированной PostgreSQL пройдена 30.11; её тестовые API-адаптеры и опрос изменений не проверяют production Auth/PostgREST/Realtime. Порядок выпуска и отдельные ворота описаны в Event Guide PR #30, `docs/KOD_ROSTA_RELEASE_RUNBOOK.md`.
