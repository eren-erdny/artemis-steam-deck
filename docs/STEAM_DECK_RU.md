# Artemis для Steam Deck

## Первая установка или переход с предыдущей сборки

1. Переключитесь в Desktop Mode. Если уже стоит Vibertemis, закройте его и сохраните копию `~/.var/app/com.artemisdesktop.ArtemisDesktopDev`. У пакетов одинаковый ID, новая установка может заменить старую.
2. Откройте [релиз steam-deck-latest](https://github.com/eren-erdny/artemis-steam-deck/releases/tag/steam-deck-latest) и скачайте **artemis-steam-deck-bundle.tar.gz**. Распакуйте в пустую папку. Внутри должны быть ровно два обычных файла, пакет и его контрольная сумма.
3. Откройте Konsole в этой папке. Следующие команды проверят пакет и установят его только для текущего пользователя. При ошибке проверки скачайте архив заново после завершения публикации.

```bash
sha256sum --check artemis-steam-deck.flatpak.sha256 &&
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo &&
flatpak install --user --or-update ./artemis-steam-deck.flatpak
```

4. Для Gaming Mode добавьте Vibertemis в Steam как стороннюю игру. Подключитесь к ПК с Apollo.

## Как получить следующую сборку

В [GitHub Actions](https://github.com/eren-erdny/artemis-steam-deck/actions/workflows/dev-build.yml) выберите **Run workflow → main → Run workflow** или отправьте коммит в `main`. Оба действия запускают сборку и публикацию в один обновляемый предварительный релиз. Дождитесь зелёных **Flatpak Development Build** и **Publish verified Steam Deck Flatpak**. Проверьте, что коммит в описании релиза совпадает с коммитом запуска.

Для пробной сборки без публикации отправьте изменения кода в ветку `fix/...` или `feature/...`. ZIP будет в **Artifacts** на странице запуска. Сборки из этих веток имеют канал `none`.

## Как проверить обновление

В Konsole выполните команду до обновления и после перезапуска клиента.

```bash
flatpak run com.artemisdesktop.ArtemisDesktopDev --build-info
```

Ожидаются `channel: rolling` и `internallyConsistent: true`. Сверьте `commit` и `sequence` с полями `source_commit` и `build_sequence` в [манифесте](https://github.com/eren-erdny/artemis-steam-deck/releases/download/steam-deck-latest/artemis-steam-deck-update.json). Если канал равен `none`, один раз установите релиз вручную по инструкции выше.

Клиент проверяет обновления при запуске и затем через 30 минут после отсутствия обновлений или ошибки. Чтобы проверить сразу, откройте **Settings → Vibertemis Features → Check for updates**. Для актуального коммита обновление не предлагается. После публикации нового коммита с большим номером сборки нажмите **Update**, дождитесь **Update installed** и перезапустите клиент. Повторный запуск workflow для прежнего коммита не создаёт обновления для уже установленной версии.

## Проверка масштабирования

1. В Apollo оставьте масштаб приложения на 100% и очистите переопределение режима дисплея для Deck. В клиенте включите виртуальный дисплей.
2. Выберите 1280×800, отключите **Match Steam Deck display** и установите **Enable Resolution Scaling** на 75%. В новой сессии проверьте по параметрам дисплея Windows, что разрешение равно 960×600.
3. Завершите сессию. В Gaming Mode при выходе Gamescope 1280×800 включите **Match Steam Deck display** и повторите тест. Ожидается 960×600 с частотой выбранного режима.
4. При масштабе 100% ожидается 1280×800. Для отдельной проверки исправленного сервера оставьте клиент на 100% и задайте приложению в Apollo 105%. Виртуальный дисплей должен получить 1344×840. После теста верните масштаб приложения на 100%.

Flatpak содержит только клиент. Для проверки шага с 105% нужен сервер с [исправлением Apollo](https://github.com/eren-erdny/Apollo/commit/9b602b77d37e6dece7ae3b3b3817ed2ec6e68ae5).
