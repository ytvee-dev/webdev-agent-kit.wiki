Установка WebDev Agent Kit для Cursor
Скачайте архив:

webdev-agent-kit-cursor.tar.gz
Распакуйте архив в .agents/ внутри frontend-проекта.

Создайте root AGENTS.md:

# AGENTS.md

Use the project-local agent policy in `.agents/AGENTS.md`.
После установки запустите:

адаптируйся
Если нужные tool capabilities доступны, агент использует их. Если capability отсутствует, агент использует fallback и честно указывает ограничения.