# HozuMegapack 1.1

**[Скачать сборку](https://github.com/hozuac/HozuMegapack-Downloads/releases/tag/v1.1)** · [English installation guide](INSTALL_EN.md)

Бесплатная сборка для XCOM 2 с War of the Chosen и всеми дополнениями. Внутри уже есть Ultimate 1.27a, LWOTC 1.2.2 и готовый список из 370 модов. Качать моды из Мастерской по отдельности не нужно. Всё можно установить вручную без лаунчера HozuMegapack.

## Как скачать

1. Откройте [релиз 1.1](https://github.com/hozuac/HozuMegapack-Downloads/releases/tag/v1.1). Внизу страницы раскройте **Assets**, если список файлов свёрнут.
2. Скачайте **все 10 частей** с окончаниями от `.001` до `.010` в одну пустую папку. Оставьте исходные имена файлов. В двух архивах с подписью **Source code** самой сборки нет.
3. Щёлкните правой кнопкой по **HozuMegapack_1.1.zip.001** и выберите **7-Zip → Распаковать здесь**. Остальные части [7-Zip](https://www.7-zip.org/) подхватит сам. Если получился один большой файл ZIP, распакуйте и его.
4. В результате у вас должны появиться три папки `Config`, `HozuMegapack`, `XCom2-WarOfTheChosen` и файл `Установка.txt`.

Если распаковка остановилась, проверьте, что на месте все десять частей и браузер не добавил к имени одной из них `(1)`. Внизу этой страницы есть способ найти повреждённую часть и перекачать только её.

## Как установить

Сохранения версии 50 можно продолжить. Для перехода с 49.1 потребуется новая кампания.

Если вы ещё не запускали War of the Chosen, запустите игру без модов до главного меню и выйдите. Закройте игру и программы запуска. Перед заменой файлов сохраните копии папок `Config` в документах и `Mods` в игре, а также файлов `dinput8.dll` и `hozuboost.ini` в `Binaries\Win64`, если они у вас есть.

### 1. Перенесите папку сборки

Перенесите распакованную папку `HozuMegapack` в корень диска C. Проверьте, что существует файл `C:\HozuMegapack\HozuMegapack_profile.txt`.

Можно выбрать другой локальный диск. Тогда замените букву диска во всех трёх путях ниже и в свойствах ярлыка.

### 2. Скопируйте файлы в игру

В Steam откройте папку установленной XCOM 2 и найдите `XCom2-WarOfTheChosen`. Если в `XCom2-WarOfTheChosen\XComGame\Mods` уже есть моды, переместите их в отдельную папку вне игры.

Скопируйте содержимое распакованной папки `XCom2-WarOfTheChosen` в одноимённую папку игры. В `XComGame\Mods` должны оказаться папки `X2WOTCCommunityHighlander` и `DLC2CommunityHighlander`. Старая копия любого из них может вызвать вылет при запуске.

### 3. Подключите моды

Откройте `Документы\My Games\XCOM2 War of the Chosen\XComGame\Config`. Замените `XComModOptions.ini` одноимённым файлом из папки `Config` архива.

В этой же папке в документах откройте **XComEngine.ini**. Найдите раздел **[Engine.DownloadableContentEnumerator]**. Уберите из него старые строки `ModRootDirs=` и вставьте эти три строки в том же порядке. Сохраните обратную косую черту в конце каждого пути. Остальные разделы не трогайте.

```ini
ModRootDirs=C:\HozuMegapack\Ultimate\
ModRootDirs=C:\HozuMegapack\Ultimate\1-SENTINEL\
ModRootDirs=C:\HozuMegapack\
```

### 4. Создайте ярлык

Найдите `XCom2-WarOfTheChosen\Binaries\Win64\XCom2.exe` и создайте для него ярлык. Откройте свойства ярлыка. В самом конце поля **Объект**, после закрывающей кавычки, поставьте пробел и вставьте следующую строку.

```text
-review -noRedScreens -allowConsole -nostartupmovies -HozuPack="C:\HozuMegapack"
```

Запустите Steam и откройте игру этим ярлыком. В окне изменений сборки вы увидите **HozuMegapack 1.1**. При запуске через другой лаунчер он может заменить список модов.

<details>
<summary>Как проверить скачанные части</summary>

Скачайте [SHA256SUMS.txt](https://github.com/hozuac/HozuMegapack-Downloads/releases/download/v1.1/SHA256SUMS.txt) в ту же папку. Откройте в ней PowerShell и выполните команду. Она покажет, какие части на месте, какие повреждены и каких не хватает.

```powershell
Get-Content -LiteralPath .\SHA256SUMS.txt | ForEach-Object {
    $hash, $part = $_ -split '  ', 2
    if (!(Test-Path -LiteralPath $part)) { "Нет файла $part" }
    elseif ((Get-FileHash -LiteralPath $part -Algorithm SHA256).Hash -eq $hash) { "В порядке $part" }
    else { "Скачайте заново $part" }
}
```

</details>

<details>
<summary>Как вернуть прежнюю установку</summary>

Закройте игру. Уберите добавленные папки обоих Highlander и файлы `dinput8.dll` и `hozuboost.ini` из `Binaries\Win64`. Верните сохранённые копии `Mods`, `Config` и файлов из `Binaries\Win64`. Папку с сохранениями трогать не нужно.

</details>
