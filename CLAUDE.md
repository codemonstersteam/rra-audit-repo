# CLAUDE.md — Контекст проекта для агента

## Проект

**rra-audit-repo** — точка входа полного аудита репозитория: критерий №1
(I/O отделён от бизнес-логики, детектор по языкам Go→TS→Python→Java) +
оркестрация критерия №2 (`rra-docs-another`). Зонтичная концепция — `rationaldev/CONCEPT.md`.

## Статус модулей

| Модуль | Статус |
|--------|--------|
| Каркас | done |
| intent (`docs/intent.md`) | done |
| Концепция (`CONCEPT.md`) | done |
| План (`PLAN.md`, `backlog.md`) | done |
| Каркас кода (E0) | todo |
| Контракт + Gherkin (E1, гейт) | todo |
| Проектный пакет (E2) | todo |
| Go-итерация S1–S5 (E3) | todo |
| Языки TS/Python/Java (E4–E6) | todo |

## Следующий шаг

E0 — каркас репозитория: `go mod init`, CLI-роутер, порт `LangModule`, CI.
Ветка `chore/scaffold`. Подробности — `PLAN.md` фаза 0 и `backlog.md`.

## Принятые решения

- Один внешний вход = одна CLI-подкоманда = один slice. Проходы B/C критерия №1
  — флаг-расширения `iograph` (`--semantic`, `--vs-spec`), поздними тикетами.
- Движок язык-агностичен; язык-специфика (AST-парсер + каталоги) — за портом
  логики `LangModule`. Порядок языков: Go → TS → Python → Java.
- Проход A для Go — на уровне `go/parser` (без `go/types`/`go list`); скрытые
  зависимости через интерфейсы уходят в проход B (LLM).
- I/O изолирован в `RepoStore` / `LLMClient` / `DocsAuditor` / `ReportSink`.
  `rra-docs-another` вызывается через `DocsAuditor` (subprocess).
- LLM провайдер-агностичен: `anthropic` (дефолт) / `openai` (любой OpenAI-совм.
  эндпоинт через `--llm-base-url`). См. `rationaldev` ADR 0001.

## Фрейм работы с агентом

> Агент: прочитай `AGENTS.md` и `skills/` перед тем как отвечать.
