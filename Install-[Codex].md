Установка WebDev Agent Kit для Codex
Скачайте архив:

webdev-agent-kit-codex.tar.gz
Распакуйте архив в .agents/ внутри frontend-проекта.

Создайте root AGENTS.md:

# AGENTS.md

Use the project-local agent policy in `.agents/AGENTS.md`.
После установки запустите:

адаптируйся
MCP/tools используются только если соответствующие capabilities доступны. Если capability отсутствует, агент должен использовать fallback и честно указать ограничения.

Не устанавливайте MCP и не меняйте конфиги без явного approval.