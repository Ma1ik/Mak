== APK БЕЗ КОМПЬЮТЕРА И ANDROID STUDIO (через GitHub) ==
1. Создай бесплатный аккаунт на github.com и новый репозиторий.
2. Загрузи в него ВСЁ содержимое этого архива, включая папку .github (кнопка Add file -> Upload files).
3. Открой вкладку Actions -> Build APK -> Run workflow. Сборка займёт 5-10 минут.
4. Внутри завершённой сборки скачай svet-v-pustote-apk, распакуй zip и установи app-debug.apk на телефон
   (разреши установку из неизвестных источников).

== ИГРА ВЧЕТВЕРОМ ПО ОДНОМУ WI-FI ==
Нужен компьютер с Node.js 18+, подключённый к тому же Wi-Fi, что и телефоны друзей.
1. npm install
2. npm run serve
3. В консоли появятся адреса вида http://192.168.x.x:3000. Каждый игрок открывает его в браузере телефона.
4. В меню: «С друзьями» -> один и тот же код комнаты -> «Войти» -> кто-то нажимает «Старт для всех».
(Если брандмауэр спросит про доступ к сети, разреши.)

== СБОРКА APK (нужны Node.js 20+, JDK 17+, Android Studio / SDK) ==
1. npm install
2. npx cap add android
3. npx cap sync android
4. cd android && ./gradlew assembleDebug   (Windows: gradlew.bat assembleDebug)
Файл: android/app/build/outputs/apk/debug/app-debug.apk
Сетевая игра внутри APK не работает: для неё открывай адрес сервера в браузере.

Без компьютера: загрузи www/index.html в сервис вроде PWABuilder или Median.co.
