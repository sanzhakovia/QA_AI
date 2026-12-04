# Skill: Test Design & Testomat.io Sync (`test-design-skill`)

## Purpose
Автономный навык для проектирования атомарного тестового покрытия на основе подтвержденных требований (`REQ-XX`) и критериев приемки Jira (Gherkin) с применением техник тест-дизайна, дедупликации и синхронизации сьютов и тест-кейсов с Testomat.io.

## Inputs
1. `confluence_page_id` (string, обязательно) — числовой ID страницы Confluence для сквозного тегирования.
2. `testomat_project_id` (string, обязательно) — идентификатор проекта в Testomat.io.
3. `approved_items` (list[object], обязательно) — список подтвержденных требований из `requirements_registry` (только со статусом `APPROVED`) в связке с соответствующими задачами Jira:
   `{ "req_id": "REQ-01", "title": "...", "logic": "...", "jira_tasks": [{ "key": "CORE-101", "layer": "BE|FE|FULL", "acceptance_criteria": "..." }] }`.
4. `dry_run` (boolean, по умолчанию `true`) — флаг режима предпросмотра. При `true` тесты только проектируются и возвращаются в ответе; при `false` создаются в Testomat.io.

## Procedure
1. **Дедупликация в Testomat.io:**
   * Вызови `testomat_search_tests(testomat_project_id, tag="@confluence:<page_id>")`, чтобы получить список уже существующих тест-кейсов и избежать дублирования.
   * Для каждого целевого функционального модуля/раздела проверь наличие существующего сьюта через `testomat_search_suites(testomat_project_id, title)`.
2. **Применение техник тест-дизайна:**
   * Для каждого `req_id` и его `acceptance_criteria` спроектируй тестовые сценарии, используя:
     * **Equivalence Partitioning & Boundary Value Analysis:** для всех полей ввода, лимитов и параметров API.
     * **Decision Table / State Transition:** для сложной бизнес-логики, ролей и смены статусов.
   * Обеспечь покрытие 3 уровней проверок: `smoke` (позитивный базовый путь), `negative` (ошибки валидации, недопустимые права/данные), `edge` (граничные значения, пустые состояния).
3. **Формирование структуры тест-кейсов и тегов:**
   * Для каждого кейса определи: `Title` (Действие + ожидаемый результат), `Preconditions`, атомарные `Steps` (действие + проверяемый `Expected Result`).
   * Проставь обязательные теги:
     * `@confluence:<page_id>`
     * `@req:<REQ-XX>`
     * `@jira:<JIRA_KEY>` (если по `REQ-XX` созданы отдельные тикеты `[BE]` и `[FE]`, привязывай API/интеграционные тесты к ключу `[BE]`, UI-тесты — к ключу `[FE]`, E2E — к обоим).
     * `@priority:high|medium|low` и тип проверки (`@smoke`, `@negative`, `@edge`).
4. **Исполнение / Синхронизация с Testomat.io:**
   * Если `dry_run == true`: не вызывай `testomat_create_suite` и `testomat_create_test`. Верни спроектированную структуру сьютов и кейсов с пометкой `PLANNED`.
   * Если `dry_run == false`: создай недостающие сьюты через `testomat_create_suite` → получи `suite_id` → создай недостающие тест-кейсы через `testomat_create_test` → зафиксируй реальные `TC-XXX`.

## Rules
* **One Case = One Check (Запрет на God-Tests):** Один тест-кейс проверяет строго одну атомарную гипотезу. Запрещено объединять позитивный и негативный сценарии в один кейс.
* **Verifiable Assertions Only:** В `Expected Result` запрещены размытые формулировки («работает корректно», «удобно отображается»). Указывай только наблюдаемые факты (HTTP-код, точный текст ошибки из требований, изменение статуса/элемента UI).
* **No TBD Specs:** Запрещено придумывать коды ошибок или тексты валидаций, которых нет во входных `approved_items`.
* **Idempotency:** Если по связке `@req:<REQ-XX>` + сценарий тест уже найден на шаге 1, не пересоздавай его — верни его существующий `TC-ID` для включения в матрицу трассируемости.
* **Graceful Degradation on API Failure:** Если API Testomat.io недоступно при `dry_run == false`, верни уже созданные ID (если часть успела создаться), код ошибки `ERR_TESTOMAT_API_FAILED` и полный текст несозданных кейсов в валидном Markdown-формате для ручного импорта.

## Output
Навык возвращает оркестратору структурированный объект:
1. `sync_status`: `PLANNED` (если `dry_run == true`) | `SYNCED` | `PARTIAL_SYNC_ERROR`.
2. `suites_and_cases`: иерархия сьютов и список тест-кейсов (`tc_id` или `PLANNED`, `title`, `type`, `priority`, `tags`, `steps`).
3. `traceability_map`: словарь соответствия для RTM: `{ "REQ-01": ["TC-101", "TC-102"], ... }`.
4. `markdown_fallback` (опционально): валидный Markdown-блок для ручного импорта в Testomat.io при сбое API.

## Completion Criteria
* [ ] Выполнена проверка существующих сьютов и тестов в Testomat.io по тегу `@confluence:<page_id>`.
* [ ] 100% переданных `approved_items` и их Acceptance Criteria покрыты позитивными, негативными и граничными сценариями.
* [ ] Каждый тест-кейс атомарен, имеет проверяемый `Expected Result` и полный набор тегов (`@confluence`, `@req`, `@jira`, `@priority`).
* [ ] Сформирован валидный `traceability_map` (и при `dry_run == false` все новые кейсы созданы в Testomat.io или переданы через fallback).
