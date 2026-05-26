# План разработки rra-audit-repo на Go — маленькими шагами

Проектирование и реализация идут строго по скиллам из `skills/`:

- `skills/program-design/SKILL.md` — opus, проектный пакет (12 шагов).
- `skills/component-tests/SKILL.md` — Gherkin как исполняемая спецификация.
- `skills/program-implementation/SKILL.md` — sonnet, реализация по тикетам (TBD).

Принцип нарезки: **один внешний вход = один slice = один тикет = одна ветка =
один PR**. Внешний вход — CLI-подкоманда. Проходы B и C критерия №1 — не новые
подкоманды, а флаг-расширения `iograph` (как опциональные LLM-тиры в других продуктах RRA), отдельными
поздними тикетами.

---

## Жёсткий гейт program-design (Шаг 0)

`program-design` не стартует без зафиксированного контракта, карты режимов
отказа в README и написанных Gherkin-сценариев. У `rra-audit-repo` нет HTTP,
роль контракта играют:

1. **CLI-контракт** — `api-specification/cli.md` (подкоманды, флаги, коды возврата).
2. **Схема отчёта** — `api-specification/report.schema.json`.

Поэтому фазы 1–3 идут **до** проектирования (фаза 4) и реализации (фаза 5).

---

## Фаза 0 — каркас (chore, 1 PR)

- `go mod init github.com/codemonstersteam/rra-audit-repo`, Go 1.23+.
- Раскладка: `cmd/rra/`, `internal/slice/<name>/`, `internal/io/` (I/O-объекты),
  `internal/domain/` (сообщения), `internal/lang/` (порт `LangModule` + Go-модуль).
- CLI-роутер (stdlib `flag` + subcommand switch).
- `rra version`, `go test ./...` зелёный. CI на PR: `vet`, `test`, `gofmt`.

**Готово:** `rra version` печатает версию; CI зелёный.

## Фаза 1 — intent (Шаг 1)

`docs/intent.md` уже есть. Уточнить одной фразой задачу продукта и сослаться на
`rationaldev/CONCEPT.md` критерий №1.

## Фаза 2 — контракт (гейт)

Ветка `feat/contract`.

- `api-specification/cli.md` — подкоманды `graph` / `iograph` (+`--semantic`,
  `--vs-spec`) / `audit` (+`--docs-only`), флаги `--lang`, `--format`,
  `--config`, `--out`, `--llm-provider`, `--llm-base-url`, `--llm-model`, коды
  возврата `0/1/2`.
- `api-specification/report.schema.json` — классификация модулей, жёсткие/мягкие
  нарушения с `file:line` и цитатой, класс «расхождение со спекой», секция
  критерия №2 (из `rra-docs-another`), метаданные прогона.
- `README.md` раздел **«Карта режимов отказа»**:

  | Интеграция | error.code | Код | Действие пользователя |
  |---|---|---|---|
  | RepoStore | `path_not_found` / `not_a_repo` / `read_error` | 2 | проверить путь |
  | RepoStore | `clone_failed` | 2 | проверить URL/доступ (если git-источник) |
  | LLMClient | `llm_rate_limited` / `llm_unavailable` / `llm_budget_exceeded` | 2 | ретрай / позже / поднять бюджет |
  | DocsAuditor | `docs_tool_missing` | 2 | установить `rra-docs-another` |
  | DocsAuditor | `docs_failed` | 2 | смотреть вывод `rra-docs-another` |

**Готово:** контракт зафиксирован, карта отказов покрывает все интеграции.

## Фаза 3 — компонентные тесты (component-tests)

Ветка `test/component-skeleton`, затем по слайсу.

- **Раннер** (Шаг 2.0): godog + фикстур-репозитории `testdata/go-good`
  (соответствует дисциплине) и `testdata/go-bad` (сырой `*sql.DB` в доменной
  функции, `time.Now()` в чистой функции, `gomock` в тесте логики) + базовые
  степы (запуск CLI, код возврата, поле JSON, наличие/цитата `file:line`).
  LLM-сценарии бьют в **стаб LLM-эндпоинта**; `DocsAuditor` — в стаб `rra-docs-another`.
- **Сценарии** (Шаг 2): на каждую подкоманду — happy + по сценарию на режим
  отказа интеграций (`N = N_подкоманд + Σ режимы_отказа`). Пишутся до кода.

**Готово:** smoke зелёный (full pipeline), `.feature` покрывают подкоманды.

## Фаза 4 — проектный пакет (program-design, Шаги 1–12)

Ветка `feat/design-audit-repo`. Артефакт — `docs/design/audit-repo/`:

- `slices.md`, `messages.md` — `AuditTarget`, `SourceFile`, `Module`,
  `ImportGraph`, `Catalog`, `Classification`, `Violation`, `CallGraph`,
  `SpecDivergence`, `IOGraphReport`, `DocsReport`, `Report`, `Error`;
- `slices/01..05-*.md` — деревья модулей, контракты, антецеденты/консеквенты,
  `## Gherkin-mapping`, таблицы юнит-тестов по формуле;
- `infrastructure.md` — CLI-роутер + I/O-объекты + порт `LangModule`;
- `contracts-graph.md` — графы вызовов + сверка;
- `backlog.md` — тикеты + хендофф-чеклист (мерж дизайн-PR = аппрув).

### I/O-объекты (Шаг 6)

| Объект | Скрывает | Контракт |
|---|---|---|
| `RepoStore` | ФС/git | `ReadSources(AuditTarget) -> ([]SourceFile, error)`, `Clone(url) -> (AuditTarget, error)` |
| `LLMClient` | LLM: Anthropic native / OpenAI-совм. (ADR 0001) | `Classify(ModulePrompt) -> (Verdict, error)` |
| `DocsAuditor` | subprocess `rra-docs-another` | `Audit(AuditTarget) -> (DocsReport, error)` |
| `ReportSink` | stdout/файл | `Write(Report) -> error` |

`LangModule` — **порт логики** (in-process, не интеграция), `Dependencies: —`.
Сырых `*os.File`, `exec.Command`, `*http.Client` в контрактах и `Deps` нет.

### Слайсы Go-итерации (порядок = дешёвое-и-ценное первым)

| # | Slice | Подкоманда | Проход | Новые интеграции | Логика-листья (юнит-тесты по формуле) |
|---|---|---|---|---|---|
| S1 | `graph` | `rra graph` | — | RepoStore, ReportSink | `NewAuditTarget`, `buildImportGraph` |
| S2 | `iograph` | `rra iograph` | A (статика) | — | `transitiveIOReachable`, `matchIOMarker`, `detectRawType`, `detectMocks`, `detectHiddenState`, `classifyModule`, `collectViolations` |
| S3 | `iograph --semantic` | флаг S2 (поздний) | B (LLM) | LLMClient | `buildModulePrompt`, `parseVerdict` |
| S4 | `iograph --vs-spec` | флаг S2 (поздний) | C (LLM) | — | `extractCallGraph`, `diffWithSpec` |
| S5 | `audit` | `rra audit` | A + критерий №2 | DocsAuditor | `mergeReports`, `generateBacklog` |

S1 первым: ставит `RepoStore` + Go `LangModule` (парсинг) + `ReportSink` и даёт
инспекционный вывод графа. **S2 — самый тяжёлый и самый ценный**: вся статика
прохода A. S3/S4 — флаг-расширения с LLM (только остаток), поздними тикетами.
S5 оркеструет: проход A (критерий №1) + `DocsAuditor` (`rra-docs-another`, критерий №2) +
сборка единого отчёта и `backlog.md`. S5 не вызывает головы других слайсов —
переиспользует их логические листья.

### Пример дерева модулей слайса S2 `iograph` Pass A (Шаг 3)

```
parseIographArgs(args)                   -> Request              # адаптер: только парсинг
runIograph(req) -> Result<IOGraphReport, Error>:                 # голова (труба)
   | NewAuditTarget(req)                 -> AuditTarget          # конструктор: валидация
   | store.ReadSources(target)           -> []SourceFile         # I/O: RepoStore (чтение)
   | lang.ParseModules(sources)          -> (ModuleSet, ImportGraph)  # логика: Go LangModule
   | classifyModules(graph)              -> Classification       # логика: достижимость I/O
   | collectViolations(classification)   -> []Violation          # логика: правила-блокеры
   | buildIOGraphReport(violations)      -> IOGraphReport         # логика
   | sink.Write(report)                  -> ()                   # I/O: ReportSink (запись)
```

Юнит-тесты (Шаг 8.1): `NewAuditTarget` (happy + ветки), `transitiveIOReachable`
(happy + цикл импортов + нет I/O), `matchIOMarker` (happy + исключение из
каталога разрешённых), `detectRawType` (сырой `*sql.DB` в сигнатуре + чистая),
`detectMocks` (`gomock` в тесте логики + без моков), `detectHiddenState`
(глобал/`init` + чисто), `classifyModule` (logic/io/head + спорный),
`collectViolations` (агрегация). Голова, адаптер, оба I/O — не юнитятся, их
зеленит Gherkin.

## Фаза 5 — реализация по тикетам (program-implementation, TBD)

После мержа дизайн-PR — S1→S5, восходящий порядок (сообщения → конструкторы +
юниты → логика + юниты → I/O без юнитов → голова без юнитов → адаптер →
подключение подкоманды). Никаких моков. Каждый тикет — отдельная ветка/PR,
`go test` + компонентные тесты зелёные, pre-push grep-самопроверка дисциплины.

**Готово по Go-итерации:** `rra iograph testdata/go-good` — чисто;
`rra iograph testdata/go-bad` — жёсткие нарушения с `file:line` и цитатой;
`rra audit .` проходит сам на себе.

## Следующие языки (отдельные эпопеи)

Движок (граф, достижимость, правила-блокеры) переиспользуется; новый язык = новый
`LangModule` + каталоги + язык-специфичные особенности:

- **TypeScript** — AST через ts-morph/`@typescript-eslint/parser`, path-alias,
  barrel-файлы, re-export, decorators (NestJS), DOM-маркеры.
- **Python** — `ast` + `libcst`, динамические импорты, monkeypatching,
  dataclass vs Pydantic.
- **Java** — JavaParser/Spoon, аннотации (`@RestController`, `@Repository`,
  `@Autowired DataSource` в slice-логике), наследование, AOP-прокси. Последней.

Каждая эпопея завершается снэпшот-тестами против `<lang>-good` / `<lang>-bad`.

---

## Карта шагов на скиллы

| Фаза | Что делаем | Скилл / шаг |
|---|---|---|
| 0 | каркас, CLI-роутер, порт `LangModule`, CI | — (chore) |
| 1 | `intent.md` | program-design Шаг 1 |
| 2 | CLI-контракт + JSON Schema + карта отказов | program-design Шаг 0 (гейт), component-tests Шаг 0 |
| 3 | godog-раннер + Gherkin на подкоманды | component-tests Шаги 0–5 |
| 4 | проектный пакет `docs/design/audit-repo/` | program-design Шаги 1–12 |
| 5 | реализация S1→S5 по тикетам | program-implementation Шаги 0–9 |

## Принципы (общие для всех шагов)

- Дешёвое-первым: проход A (статика, без ИИ) → проходы B/C (LLM на остатке).
  LLM зовётся только на спорных модулях и сверке со спекой.
- Один язык за итерацию; движок язык-агностичен, каталоги — за портом `LangModule`.
- Каталог разрешённых импортов ведётся явно и пополняется по ложноположительным.
- RRA подчиняется правилу «остановиться и сообщить»: расхождение «код vs
  contracts-graph.md» — отдельный класс отчёта, не «снижение балла».
- RRA правдив сам себе: `rra audit .` обязан проходить собственный аудит.
