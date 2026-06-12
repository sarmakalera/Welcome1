# WelcomePlugin — altyn.games
## Paper 1.21.1

### Функции
- 📢 Приветственное сообщение в чат с онлайном, счётчиком входов
- 🏷️ Title/Subtitle на экране при входе
- 👁️ Эффект головы Стража (Elder Guardian curse animation)
- 🔆 Boss bar с анимацией
- ✨ Частицы (FIREWORKS_SPARK, SPELL_MOB, ENCHANTMENT_TABLE)
- 🔊 Звук при входе
- 📊 Счётчик входов каждого игрока
- ⚙️ Полная настройка через config.yml

### Плейсхолдеры
| Плейсхолдер | Описание |
|---|---|
| `{player}` | Имя игрока |
| `{online}` | Текущий онлайн |
| `{max_online}` | Максимальный онлайн |
| `{joins}` | Количество входов игрока |

### Команды
| Команда | Описание | Право |
|---|---|---|
| `/welcome` | Показать приветствие снова | `welcome.use` |
| `/welcome reload` | Перезагрузить конфиг | `welcome.admin` |

---

## Сборка (требуется Java 21 + Maven)

```bash
cd WelcomePlugin
mvn clean package
```

Готовый файл появится в `target/WelcomePlugin-1.0.0.jar`

Скопируйте в папку `plugins/` вашего Paper-сервера.

---

## Структура проекта

```
WelcomePlugin/
├── pom.xml
└── src/main/
    ├── java/games/altyn/welcome/
    │   ├── WelcomePlugin.java       ← Главный класс
    │   ├── WelcomeManager.java      ← Эффекты и сообщения
    │   ├── PlayerDataManager.java   ← Данные игроков (кол-во входов)
    │   ├── JoinListener.java        ← Обработка входа
    │   └── WelcomeCommand.java      ← Команда /welcome
    └── resources/
        ├── plugin.yml
        └── config.yml
```

## Установка

1. Собрать: `mvn clean package`
2. Скопировать `target/WelcomePlugin-1.0.0.jar` в `plugins/`
3. Перезапустить сервер
4. Настроить `plugins/WelcomePlugin/config.yml`

## Требования

- Paper 1.21.1+
- Java 21+
