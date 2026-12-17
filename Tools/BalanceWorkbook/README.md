# Сравнительная книга совместимости

Инструмент оставлен для сравнения прежних пресетов Historical и Target и проверки совместимости их экспорта. Основная игра использует PlayerRules и составной каталог; значения Target не заменяют её баланс. Для текущего каталога используйте [AlbumDesign2026](../AlbumDesign2026/README.md) и свежий [Player runtime-экспорт](../../docs/balance/assembly-runtime.json).

Если нужна сравнительная книга:

1. В Unity выполните `Paper Defense > Export mechanics and balance JSON` или `PaperDefense.Editor.BalanceWorkbookExport.Export()` для свежего `docs/balance/balance-data.json`.
2. Настройте bundled `@oai/artifact-tool` по инструкции в Tools/BalanceWorkbook/Build.ps1.
3. Выполните `Tools/BalanceWorkbook/Build.ps1` из корня проекта.

Параметр `-CurrentEvidence` принимает пути к свежим отчётам. Их контрольные суммы попадут в книгу.
