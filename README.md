<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=go-gin-example">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# REST API на Go с Gin и SQLite

[![CI](https://github.com/hexlet-components/go-gin-example/actions/workflows/ci.yml/badge.svg)](https://github.com/hexlet-components/go-gin-example/actions/workflows/ci.yml)
[![Check](https://github.com/hexlet-components/go-gin-example/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/go-gin-example/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=go-gin-example), образовательного проекта.

## Зачем это нужно

REST API на [Gin](https://gin-gonic.com/): маршруты, обработчики, миграции [goose](https://github.com/pressly/goose), сгенерированный [sqlc](https://sqlc.dev/) слой доступа к базе и интеграционные тесты на `httptest`.

Служит образцом раскладки Go-приложения, которое больше одного файла: команды в _cmd_, обработчики в _handlers_, работа с базой в _db_. На него ссылается шаг проекта «Сокращатель ссылок» как на пример, с которым можно сверяться.

## Requirements

- Go 1.26

## Commands

```bash
make install     # download dependencies
make db-migrate  # apply migrations
make dev         # run the API server at http://localhost:8080
make lint        # gofmt check and go vet
make test        # run tests
make help        # show all targets
```

База данных SQLite, файл создаётся миграциями рядом с проектом, ставить ничего не нужно. Код доступа к базе генерируется из _db/queries_ командой `make db-generate`: `sqlc` объявлен в `go.mod` директивой `tool` и зовётся через `go tool`, отдельная установка ему не нужна.
