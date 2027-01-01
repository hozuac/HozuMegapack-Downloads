# HozuMegapack 1.1

**[Скачать сборку](https://github.com/hozuac/HozuMegapack-Downloads/releases/tag/v1.1)** · [English installation guide](INSTALL_EN.md)

Бесплатная сборка для XCOM 2 с War of the Chosen и всеми дополнениями. Внутри уже есть Ultimate 1.27a, LWOTC 1.2.2 и готовый список из 370 модов. Качать моды из Мастерской по отдельности не нужно. Всё можно установить вручную без лаунчера HozuMegapack.

## Как скачать

1. Откройте [релиз 1.1](https://github.com/hozuac/HozuMegapack-Downloads/releases/tag/v1.1). Внизу страницы раскройте **Assets**, если список файлов свёрнут.
2. Скачайте **все 10 частей** с окончаниями от `.001` до `.010` в одну пустую папку. Оставьте исходные имена файлов. В двух архивах с подписью **Source code** самой сборки нет.
3. Щёлкните правой кнопкой по **HozuMegapack_1.1.zip.001** и выберите **7-Zip → Распаковать здесь**. Остальные части [7-Zip](https://www.7-zip.org/) подхватит сам. Если получился один большой файл ZIP, распакуйте и его.
4. В результате у вас должны появиться три папки `Config`, `HozuMegapack`, `XCom2-WarOfTheChosen` и файл `Установка.txt`.

Если распаковка остановилась, проверьте, что на месте все десять частей и браузер не добавил к имени одной из них `(1)`. Внизу этой страницы есть способ найти повреждённую часть и перекачать только её.

В архиве лежит старая инструкция. Используйте [обновлённый файл «Установка.txt»](Установка.txt) или выберите способ установки ниже.

**[Через AML](#запуск-через-aml)** · **[Без AML, через ярлык](#запуск-через-ярлык)**

Если сборка на другом диске, замените `C:\HozuMegapack` на свой путь. С версии 50 можно продолжить кампанию. После версии 49.1 начните новую. Перед установкой сохраните копии папок Config и Mods и заменяемых файлов из Binaries.

## Запуск через AML

Если файлы уже скопированы, начните с пункта 6. AML сам настроит игру. Папку Config из архива не трогайте.

1. Закройте игру и лаунчеры. Распакуйте архив в пустую папку. Если скачали 10 частей, положите их рядом и распакуйте через 7-Zip только HozuMegapack_1.1.zip.001.

2. Перенесите папку HozuMegapack в корень диска C. Проверьте, что у вас есть файл `C:\HozuMegapack\HozuMegapack_profile.txt`.

3. Откройте папку с установленной игрой XCOM 2.

4. Перейдите в папку XCom2-WarOfTheChosen.

5. Из папки XCom2-WarOfTheChosen в архиве скопируйте Binaries и XComGame в папку XCom2-WarOfTheChosen, которую открыли в пункте 4.

6. В AML откройте Options -> Settings. В списке Mod Directories оставьте путь к игровой папке XCom2-WarOfTheChosen\XComGame\Mods. Если его нет, добавьте эту папку. Затем добавьте ещё три пути.

   ```text
   C:\HozuMegapack\Ultimate
   C:\HozuMegapack\Ultimate\1-SENTINEL
   C:\HozuMegapack
   ```

7. В конце поля Active arguments через пробел добавьте эту строку.

   ```text
   -HozuPack="C:\HozuMegapack"
   ```

8. Нажмите OK и перезапустите AML. Выберите File -> Search for new mods.

9. Откройте вкладку Profiles, нажмите Load и выберите файл профиля.

   ```text
   C:\HozuMegapack\HozuMegapack_profile.txt
   ```

10. В окне «Adopt profile? 370 mods found.» нажмите Yes. Затем нажмите Run War of the Chosen.

## Запуск через ярлык

Если файлы уже скопированы, начните с пункта 6. Не заменяйте свой XComModOptions.ini файлом из архива.

1. Закройте игру и лаунчеры. Распакуйте архив в пустую папку. Если скачали 10 частей, положите их рядом и распакуйте через 7-Zip только HozuMegapack_1.1.zip.001.

2. Перенесите папку HozuMegapack в корень диска C. Проверьте, что у вас есть файл `C:\HozuMegapack\HozuMegapack_profile.txt`.

3. Откройте папку с установленной игрой XCOM 2.

4. Перейдите в папку XCom2-WarOfTheChosen.

5. Из папки XCom2-WarOfTheChosen в архиве скопируйте Binaries и XComGame в папку XCom2-WarOfTheChosen, которую открыли в пункте 4.

6. Если вы ещё не запускали War of the Chosen, запустите игру без модов до главного меню. Закройте игру и лаунчеры. Сохраните копию папки Config из Документов.

   ```text
   Документы\My Games\XCOM2 War of the Chosen\XComGame\Config
   ```

7. Откройте в Блокноте XComModOptions.ini из Документов. Найдите раздел [IniVersion]. Он должен остаться без изменений.

   Если раздела нет, верните файл из копии, сделанной до установки. Если такой копии нет, переместите файл из Config в другую папку, запустите War of the Chosen без модов до главного меню и выйдите. Снова откройте XComModOptions.ini в Документах.

   Во втором окне откройте Config\XComModOptions.ini из архива. Скопируйте только 370 строк, которые начинаются с ActiveMods=. В файле из Документов вставьте их под [Engine.XComModOptions] вместо старых строк ActiveMods=. Сохраните файл в Документах.

8. В папке Config в Документах откройте XComEngine.ini. В разделе [Engine.DownloadableContentEnumerator] замените только строки ModRootDirs= на следующие четыре и сохраните файл.

   ```text
   ModRootDirs=../../XcomGame/Mods/
   ModRootDirs=C:\HozuMegapack\Ultimate\
   ModRootDirs=C:\HozuMegapack\Ultimate\1-SENTINEL\
   ModRootDirs=C:\HozuMegapack\
   ```

   Первая строка указывает на игровую папку Mods с обоими Highlander. Если у вас уже указан полный путь к ней, оставьте его вместо первой строки.

9. Создайте ярлык для файла XCom2.exe из папки игры.

   ```text
   XCom2-WarOfTheChosen\Binaries\Win64\XCom2.exe
   ```

   Щёлкните по ярлыку правой кнопкой мыши и откройте «Свойства». В конце поля «Объект» после закрывающей кавычки поставьте пробел, добавьте строку ниже и нажмите «ОК».

   ```text
   -review -noRedScreens -allowConsole -nostartupmovies -HozuPack="C:\HozuMegapack"
   ```

10. Запустите Steam и откройте игру через этот ярлык. В окне изменений  должна появиться версия HozuMegapack 1.1. Для следующих запусков  используйте этот же ярлык.

## Как проверить запуск

При любом способе запуска в окне изменений сборки должна отображаться версия **HozuMegapack 1.1**.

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

Закройте игру и лаунчеры. Если настраивали AML, уберите три добавленные папки и параметр `-HozuPack` из его настроек. Если сохраняли свой профиль, загрузите его через Profiles → Load после возврата файлов. Уберите добавленные папки обоих Highlander и файлы `dinput8.dll` и `hozuboost.ini` из `Binaries\Win64`. Верните сохранённые копии `Mods`, `Config` и файлов из `Binaries\Win64`. Папку с сохранениями трогать не нужно.

</details>
