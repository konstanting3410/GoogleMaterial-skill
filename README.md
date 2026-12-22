# Material Motion для After Effects

`material-motion.zip` — готовый скилл для передачи. В нём инструкции, справочники Material Motion 2 / 3 и инструменты, которые создают редактируемые нативные ключи After Effects. Распространяйте ZIP вместе с этой памяткой. Архив содержит только файлы скилла и тестовые скрипты. Проекты .aep, медиа, настройки и ключи доступа в комплект не входят.

## 1. Установите скилл в Codex

1. Распакуйте архив. Скопируйте папку `material-motion` целиком в папку скиллов. Для всех проектов используйте `~/.agents/skills/` на macOS или `%USERPROFILE%\.agents\skills\` на Windows. Для одного проекта используйте `.agents/skills/` в его рабочей папке. Создайте каталог, если его ещё нет.
2. Проверьте структуру. В выбранной папке должен лежать файл `material-motion/SKILL.md`, рядом с ним — `references/` и `scripts/`. При обновлении замените целиком старую папку `material-motion` в том же месте.
3. Откройте новый чат в Codex и вызовите `$material-motion`. В приложении можно выбрать Material Motion в списке Skills. Если скилл не появился, перезапустите Codex. [Документация Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 2. Подключите After Effects для прямого управления

Для работы с открытой композицией используйте After Effects на macOS или Windows, Node.js 18+ и AE MCP Bridge. Bridge устанавливается отдельно. Если он уже подключён к Codex, переходите к проверке. Для новой установки следуйте инструкции автора Bridge. При установленном Codex CLI сервер можно добавить так. [Установка AE MCP Bridge](https://github.com/solomondivyananth/aftereffects-mcp#install) · [Добавление MCP в Codex](https://learn.chatgpt.com/docs/extend/mcp?surface=cli#configure-with-the-cli)

```sh
npx aftereffects-mcp-install
codex mcp add after-effects -- npx -y aftereffects-mcp
codex mcp list
```

Перезапустите AE после установки панели. Откройте **Window → Extensions → AE MCP Bridge** и дождитесь статуса `Listening on 127.0.0.1:7788`. Откройте тестовую композицию в After Effects. В новом чате Codex отправьте запрос:

> $material-motion Проанализируй активную композицию в After Effects по Material 2, без правок.

В ответе должны появиться имя реальной композиции и данные о её слоях. Для первого теста с правками используйте копию проекта, если Bridge требует указать разрешённый для записи проект. [Панель и режим записи AE MCP Bridge](https://github.com/solomondivyananth/aftereffects-mcp#safety)

## Ручной запуск без Bridge

Попросите агента подготовить план и скомпилировать его в `.jsx` через `scripts/compile.cjs`. Откройте в AE целевую композицию и запустите сгенерированный файл через **File → Scripts → Run Script File**. Описание плана находится в `material-motion/references/after-effects.md`. [Справка Adobe](https://helpx.adobe.com/after-effects/desktop/automate-in-after-effects/automate-animation/scripts.html)

## Установка в других клиентах

- В **ChatGPT** с доступом к Skills загрузите ZIP через **Plugins → Skills → Add → Upload from your computer**. Доступ зависит от плана и настроек рабочего пространства. Веб-чат использует свою конфигурацию инструментов. Для прямого подключения к локальному AE используйте описанную выше связку с Codex. [Справка ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- В **Claude** ZIP загружается через **Customize → Skills → Create skill → Upload a skill**. Прямое управление локальным AE требует отдельно настроенного MCP в совместимом клиенте. [Справка Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
