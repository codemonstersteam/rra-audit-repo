# Backlog — rra-audit-repo

Порядок — из [`PLAN.md`](./PLAN.md): гейт (контракт + Gherkin) → проектный пакет →
слайсы Go-итерации → следующие языки. Правило «один тикет = один slice = одна
ветка = один PR».

---

## E0. Каркас (chore)

Go-модуль, раскладка (`cmd/rra`, `internal/slice`, `internal/io`,
`internal/domain`, `internal/lang`), CLI-роутер, `rra version`, CI на PR.
**Готово:** main зелёный.

## E1. Контракт + Gherkin (гейт program-design)

- `docs/intent.md`, `api-specification/cli.md`, `report.schema.json`.
- README «Карта режимов отказа» (RepoStore / LLMClient / DocsAuditor).
- godog-раннер + фикстуры `testdata/go-good|go-bad` + базовые степы.
- Gherkin на подкоманды: happy + режимы отказа.
**Готово:** smoke зелёный; контракт зафиксирован.

## E2. Проектный пакет (program-design, Шаги 1–12)

`docs/design/audit-repo/`: `slices.md`, `messages.md`, карточки слайсов,
`infrastructure.md` (+ порт `LangModule`), `contracts-graph.md`, `backlog.md`
с хендофф-чеклистом. **Готово:** дизайн-PR смержен (= аппрув).

## E3. Go-итерация — слайсы (program-implementation)

| Тикет | Slice | Подкоманда | Проход | Новые I/O |
|---|---|---|---|---|
| S1 | `graph` | `graph` | — | RepoStore, ReportSink |
| S2 | `iograph` | `iograph` | A (статика) | — |
| S3 | `iograph --semantic` | флаг S2 (поздний) | B (LLM) | LLMClient |
| S4 | `iograph --vs-spec` | флаг S2 (поздний) | C (LLM) | — |
| S5 | `audit` | `audit` | A + критерий №2 | DocsAuditor |

S2 — самый тяжёлый (вся статика прохода A). LLM появляется только в поздних
S3/S4. S5 оркеструет критерий №1 + `rra-docs-another` (критерий №2) + единый отчёт и
`backlog.md` тикетов на починку.

## E4. TypeScript-модуль

Новый `LangModule` (ts-morph), каталоги TS из `rationaldev/CONCEPT.md`,
особенности: path-alias, barrel/re-export, decorators (NestJS), DOM-маркеры.
Снэпшоты против `ts-good`/`ts-bad`.

## E5. Python-модуль

`ast` + `libcst`, каталоги Python, особенности: динамические импорты,
monkeypatching, dataclass vs Pydantic. Снэпшоты против `py-good`/`py-bad`.

## E6. Java-модуль (последним)

JavaParser/Spoon, каталоги Java + аннотационные сигналы (`@RestController`,
`@Repository`, `@Autowired DataSource` в slice-логике), наследование, AOP.
Снэпшоты против `java-good`/`java-bad`.

## E7. Отчёт и самоаудит

`audit-report`: единый MD + JSON, генерация `backlog.md` в форме автора,
класс «расхождение со спецификацией». `rra audit .` проходит сам на себе; CI
падает по жёстким нарушениям.

---

## Принципы работы с backlog

- Тикет не стартует без `intent` слайса и согласованного `contracts-graph.md`.
- TBD: main всегда зелёный, ветки живут часы–день.
- При расхождении «код vs спека» — **остановиться и сообщить**, отдельный класс
  отчёта, не «снижение балла».
- Каталог разрешённых импортов пополняется по ложноположительным.
