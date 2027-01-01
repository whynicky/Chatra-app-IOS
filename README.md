<div align="center">

# Chatra

**Mobile app**

Мобильное приложение образовательной платформы Chatra.

<p>
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?style=flat-square">
  <img alt="iOS" src="https://img.shields.io/badge/iOS-111827?style=flat-square">
  <img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?style=flat-square">
</p>

<p><a href="#быстрый-старт">Быстрый старт</a> · <a href="#адрес-сервера">Адрес сервера</a> · <a href="#структура-проекта">Структура</a></p>

</div>

---

## Быстрый старт

### 1. Клонируйте проект

```bash
git clone https://github.com/whynicky19/chatra-app.git
cd chatra-app
```

### 2. Установите зависимости

```bash
flutter pub get
```

### 3. Запустите приложение

```bash
flutter run
```

В режиме разработки адрес локального бэкенда выбирается автоматически
для Android-эмулятора и iOS-симулятора. Бэкенд должен быть запущен отдельно.

---

## Адрес сервера

Для физического устройства или другого сервера передайте `API_URL`:

```bash
flutter run --dart-define=API_URL=http://192.168.X.X:8000
```

Замените `192.168.X.X` на локальный IP компьютера с бэкендом.

| Среда | Адрес бэкенда |
| :--- | :--- |
| Android-эмулятор | `http://10.0.2.2:8000` |
| iOS-симулятор | `http://127.0.0.1:8000` |
| Реальное устройство в Wi-Fi | `http://192.168.X.X:8000` |
| Продакшен | `https://your-domain.com` |

Передавайте адрес **без `/api`**: приложение добавляет этот суффикс само.
Для release-сборок адрес сервера обязателен.

---

## Структура проекта

```
lib/
├── main.dart
├── theme/
│   └── app_theme.dart        # Цвета и тема
├── services/
│   └── api_service.dart      # HTTP-клиент
├── providers/
│   └── auth_provider.dart    # Состояние авторизации
└── screens/
    ├── main_shell.dart        # Bottom navigation
    ├── auth/                  # Вход / регистрация
    ├── home/                  # Каталог классов
    ├── classes/               # Детали класса + AI чат
    ├── chats/                 # Чаты
    ├── ai/                    # AI ассистент
    └── settings/              # Настройки
```

---

API_URL=https://api.chatra.aican.cloud ./scripts/run_device_release.sh

<div align="center">
  <sub>© 2026 Chatra. All rights reserved.</sub>
</div>
