# Проверка файлов Kinotor 0.1.19

Скачивайте программу из [официального релиза](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.19). Для каждого EXE и APK указана отдельная сумма SHA-256. [Скачать полный список для проверки](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.19/SHA256SUMS.txt).

## Как сверить SHA-256

В Windows откройте PowerShell в папке загрузки и укажите имя скачанного файла.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Kinotor-Setup-0.1.19.exe'
```

Сравните все 64 символа со строкой своего файла. Регистр букв не важен. Если сумма отличается, не запускайте файл. Скачайте его заново из официального релиза.

## Отчёты VirusTotal для 0.1.19

У каждой сборки свой отчёт. Выберите строку с точным именем файла и сверьте SHA-256. Результаты отдельных антивирусов могут меняться при повторных проверках.

| Файл | SHA-256 | VirusTotal |
| --- | --- | :---: |
| `Kinotor-Setup-0.1.19.exe` | `d82feb1907c406849d87b437ca0bd53c0727b0bd94647bb8d005af21932659e5` | [Отчёт](https://www.virustotal.com/gui/file/d82feb1907c406849d87b437ca0bd53c0727b0bd94647bb8d005af21932659e5?nocache=1) |
| `Kinotor-Portable-0.1.19.exe` | `f33a9f6a430551f6e0950fe7c4dfa0430aa4652c7126a4e2815d4a61ac19d359` | [Отчёт](https://www.virustotal.com/gui/file/f33a9f6a430551f6e0950fe7c4dfa0430aa4652c7126a4e2815d4a61ac19d359?nocache=1) |
| `Kinotor-0.1.19-universal.apk` | `a9ab4223347bbd43b7bc028d96f52ee446d2804dd0eed8c0783e658eca92d156` | [Отчёт](https://www.virustotal.com/gui/file/a9ab4223347bbd43b7bc028d96f52ee446d2804dd0eed8c0783e658eca92d156?nocache=1) |
| `Kinotor-0.1.19-arm64-v8a.apk` | `96a9e1718c3174e2edb54f2f74bdfb21622380d474f07175282c1731667fa8bb` | [Отчёт](https://www.virustotal.com/gui/file/96a9e1718c3174e2edb54f2f74bdfb21622380d474f07175282c1731667fa8bb?nocache=1) |
| `Kinotor-0.1.19-armeabi-v7a.apk` | `86317fbdcb7e68ca2c108a8370b0567862a5cda56a9d1d3180c7d7fb428880fb` | [Отчёт](https://www.virustotal.com/gui/file/86317fbdcb7e68ca2c108a8370b0567862a5cda56a9d1d3180c7d7fb428880fb?nocache=1) |
| `Kinotor-0.1.19-x86.apk` | `f27f9b1b18088b11c658b3fdd43d1b3721c6ab4634c98cd3ce7b4d7497123d79` | [Отчёт](https://www.virustotal.com/gui/file/f27f9b1b18088b11c658b3fdd43d1b3721c6ab4634c98cd3ce7b4d7497123d79?nocache=1) |
| `Kinotor-0.1.19-x86_64.apk` | `15407013021465c6514c4c6207f5aee6001601c21f1f925eb299cee1e7b0ff30` | [Отчёт](https://www.virustotal.com/gui/file/15407013021465c6514c4c6207f5aee6001601c21f1f925eb299cee1e7b0ff30?nocache=1) |

## Архив проверок 0.1.7

[Релиз 0.1.7](https://github.com/wendercurent/KINOTOR/releases/tag/v0.1.7) · [Контрольные суммы 0.1.7](https://github.com/wendercurent/KINOTOR/releases/download/v0.1.7/SHA256SUMS.txt)

| Файл | SHA-256 | VirusTotal |
|---|---|---|
| Kinotor-Setup-0.1.7.exe | `355eaa51fdbb2962666ca4eb240a670896b23a13c970ddcb0f54b827bcc4d034` | [0/48](https://www.virustotal.com/gui/file/355eaa51fdbb2962666ca4eb240a670896b23a13c970ddcb0f54b827bcc4d034) |
| Kinotor-Portable-0.1.7.exe | `413d63f6a8e4cf466c228b8d5e4ca9efc65b996dce3c017b923a1097b8d2bbb9` | [0/63](https://www.virustotal.com/gui/file/413d63f6a8e4cf466c228b8d5e4ca9efc65b996dce3c017b923a1097b8d2bbb9) |
| Kinotor-0.1.7-universal.apk | `f2032cbf925965f41b39bde73e49e948950e37786be27d8085afbd54a1bdfe7b` | [0/63](https://www.virustotal.com/gui/file/f2032cbf925965f41b39bde73e49e948950e37786be27d8085afbd54a1bdfe7b) |
| Kinotor-0.1.7-arm64-v8a.apk | `36be50db141e57400de0c62bce1137c951425eeb4bbd7650f8ea3ef8870392a7` | [0/65](https://www.virustotal.com/gui/file/36be50db141e57400de0c62bce1137c951425eeb4bbd7650f8ea3ef8870392a7) |
| Kinotor-0.1.7-armeabi-v7a.apk | `5811f0e5fcf0203ff102003db5f69919f1b72e9a25d627f1e63fb007f4331b50` | [0/65](https://www.virustotal.com/gui/file/5811f0e5fcf0203ff102003db5f69919f1b72e9a25d627f1e63fb007f4331b50) |
| Kinotor-0.1.7-x86.apk | `2a7f1b8be167df59b676eca3d7d34498e88cb58db1c8d2ecf525aedb828663c1` | [0/52](https://www.virustotal.com/gui/file/2a7f1b8be167df59b676eca3d7d34498e88cb58db1c8d2ecf525aedb828663c1) |
| Kinotor-0.1.7-x86_64.apk | `6e65660046098863ebcb8b45aa65c399818d367d1048d03b2226952033af3609` | [0/67](https://www.virustotal.com/gui/file/6e65660046098863ebcb8b45aa65c399818d367d1048d03b2226952033af3609) |

В отчётах VirusTotal от 17 декабря 2026 года ни один из ответивших движков не отметил файлы как вредоносные. Число после косой черты показывает, сколько движков вернули результат. Часть проверок завершилась по тайм-ауту. Результаты могут измениться. Если сервис отмечает файл, изучите подробности перед запуском. Совпадение суммы подтверждает, что скачан тот же файл, который опубликован в релизе.

## Подписи

Windows-сборки без цифровой подписи. Все варианты Android подписаны одним ключом Kinotor. Отпечаток SHA-256 сертификата Android для пакета `ru.kinoflow.android.full` приведён ниже.

```text
E4:65:D8:F7:5A:20:0B:06:82:9E:54:AB:22:B7:C7:DA:0C:3C:59:41:77:87:C2:3C:05:8D:22:14:8B:C2:0B:AB
```

## Сообщить об уязвимости

Для связи с разработчиком используйте [@kinotorapp](https://t.me/kinotorapp). Не публикуйте секретные ключи, данные профиля или коды приглашений в открытых обсуждениях.
