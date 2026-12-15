# Kl1ni VPN — Сборка APK за 3 минуты

Этот архив содержит готовый веб-интерфейс **Kl1ni VPN** (в стиле Apple с 3D-цветком, темами оформления, загрузкой обоев и иконки кнопки) и автоматический сценарий сборки Android `.apk` через GitHub Actions.

## Как получить готовый .apk без установки Android Studio:

1. Создай новый репозиторий на [GitHub](https://github.com/new) (например, `kl1ni-vpn`).
2. Распакуй этот архив и загрузи все файлы (`www/index.html`, `package.json`, `capacitor.config.json`, `.github/workflows/build-apk.yml`) в корень репозитория.
3. Открой вкладку **Actions** в репозитории GitHub — сборка **Build Kl1ni VPN APK** запустится автоматически (или нажми **Run workflow**).
4. Через 2–3 минуты нажми на завершённую задачу с зелёной галочкой и скачай файл **Kl1niVPN-debug-apk** (`app-debug.apk`) в разделе **Artifacts**.
5. Установи `app-debug.apk` на свой Android-смартфон.
