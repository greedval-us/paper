# Инструменты

Команды запускаются из корня проекта.

- `python -m unittest discover -s Tools/tests` проверяет извлечение игровых текстов.
- [Проверка баланса](AlbumDesign2026/README.md) запускается командой `node --test Tools/AlbumDesign2026/verify-balance.test.mjs`.
- [BalanceWorkbook](BalanceWorkbook) собирает книгу из свежего экспорта Unity. Для Build.ps1 нужен локальный Node.js из комплекта Codex с пакетом @oai/artifact-tool.
- [Проверки сборки](Release/run-player-checks.ps1) запускаются для готового игрового клиента.

В каталоге docs сохранены три входных файла. [Баланс альбома](../docs/balance/album-balance-v1.json) нужен импортёру и тестам, [шаблоны](../docs/validation/content/before/templates.json) используются при миграции контента. [Экспорт каталога](../docs/balance/assembly-runtime.json) нужен для сравнения характеристик.
