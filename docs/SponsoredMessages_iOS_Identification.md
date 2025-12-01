# Как sponsoredMessages понимает, что вызов идёт с iOS

## Обзор

Telegram API `messages.getSponsoredMessages` определяет, что запрос поступает с iOS клиента, через несколько механизмов, встроенных в MTProto протокол.

## Механизм идентификации платформы

### 1. initConnection wrapper

Каждый **первый запрос в сессии** оборачивается в `invokeWithLayer` + `initConnection`. Это необходимо для того, чтобы сервер знал, с каким клиентом он работает. После первого запроса сервер кэширует эту информацию и использует её для всех последующих запросов в рамках этой сессии. Это происходит в файле:
- `submodules/MtProtoKit/Sources/MTRequestMessageService.m` (строки 436-470)

```objc
// invokeWithLayer
[buffer appendInt32:(int32_t)0xda9b0d0d];
[buffer appendInt32:(int32_t)[_serialization currentLayer]];

// initConnection (0xc1cd5ea9)
[buffer appendInt32:(int32_t)0xc1cd5ea9];
[buffer appendInt32:flags];
[buffer appendInt32:(int32_t)_apiEnvironment.apiId];
[buffer appendTLString:_apiEnvironment.deviceModel];
[buffer appendTLString:_apiEnvironment.systemVersion];
[buffer appendTLString:_apiEnvironment.appVersion];
[buffer appendTLString:_apiEnvironment.systemLangCode];
[buffer appendTLString:_apiEnvironment.langPack];
[buffer appendTLString:_apiEnvironment.langPackCode];
```

### 2. MTApiEnvironment - Данные о платформе

Класс `MTApiEnvironment` (`submodules/MtProtoKit/Sources/MTApiEnvironment.m`) собирает информацию о платформе:

```objc
// Строки 380-408
#if TARGET_OS_IPHONE
    _systemVersion = [[UIDevice currentDevice] systemVersion];
#else
    NSProcessInfo *pInfo = [NSProcessInfo processInfo];
    _systemVersion = [[[pInfo operatingSystemVersionString] componentsSeparatedByString:@" "] objectAtIndex:1];
#endif

// langPack определяет платформу
#if TARGET_OS_OSX
    _langPack = @"macos";
#else
    _langPack = @"ios";  // <-- Ключевой параметр для iOS
#endif
```

### 3. Параметры идентификации

Сервер получает следующие данные, которые идентифицируют iOS:

| Параметр | Значение для iOS | Описание |
|----------|-----------------|----------|
| `api_id` | Уникальный ID | API ID приложения (регистрируется на my.telegram.org) |
| `device_model` | iPhone 14 Pro и т.д. | Модель устройства |
| `system_version` | 17.1.1 | Версия iOS |
| `app_version` | 10.3 (12345) | Версия приложения |
| `system_lang_code` | en-US | Язык системы |
| `lang_pack` | **"ios"** | **Ключевой идентификатор платформы** - этот параметр напрямую указывает серверу тип клиента. Значение "ios" устанавливается автоматически при компиляции для iOS (через условную компиляцию `#if TARGET_OS_IPHONE`), поэтому его нельзя подделать без пересборки приложения |
| `lang_pack_code` | en | Код языкового пакета |

### 4. Определение модели устройства

Файл `MTApiEnvironment.m` содержит полный маппинг идентификаторов устройств к человекочитаемым названиям. Этот список регулярно обновляется с выходом новых устройств Apple:

```objc
- (NSString *)platformString
{
    NSString *platform = [self platform]; // Получает hw.machine (например "iPhone15,2")
    
    // Примеры маппинга (список постоянно расширяется):
    if ([platform isEqualToString:@"iPhone15,2"])
        return @"iPhone 14 Pro";
    if ([platform hasPrefix:@"iPhone"])
        return @"Unknown iPhone";  // Fallback для новых моделей
    // ... и т.д. для всех моделей iPhone, iPad, iPod
}
```

## Как сервер использует эту информацию

### API вызов getSponsoredMessages

Файл: `submodules/TelegramCore/Sources/TelegramEngine/Messages/AdMessages.swift`

```swift
// Строка 501
return account.network.request(Api.functions.messages.getSponsoredMessages(flags: flags, peer: inputPeer, msgId: messageId?.id))
```

Когда этот запрос отправляется:

1. **MTProto добавляет initConnection wrapper** (при первом запросе в сессии)
2. **Сервер видит `lang_pack = "ios"`** и знает, что это iOS клиент
3. **Сервер проверяет `api_id`** - это уникальный идентификатор официального iOS приложения
4. **Сервер может вернуть iOS-специфичную рекламу** на основе этих данных

## Схема потока данных

```
┌─────────────────────────────────────────────────────────────────┐
│                     iOS Telegram App                             │
│                                                                  │
│  AdMessagesHistoryContext.activate()                            │
│           │                                                      │
│           ▼                                                      │
│  network.request(Api.functions.messages.getSponsoredMessages)   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MTRequestMessageService                       │
│                                                                  │
│  decorateRequestData() добавляет:                               │
│  ├── invokeWithLayer (0xda9b0d0d)                               │
│  │   └── layer number (текущая версия API)                      │
│  └── initConnection (0xc1cd5ea9)                                │
│      ├── api_id: <уникальный ID iOS приложения>                 │
│      ├── device_model: "iPhone 16 Pro"                          │
│      ├── system_version: "18.0"                                 │
│      ├── app_version: "11.0 (12345)"                            │
│      ├── system_lang_code: "en-US"                              │
│      ├── lang_pack: "ios"  ◄── Ключевой идентификатор           │
│      └── lang_pack_code: "en"                                   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Telegram Server                               │
│                                                                  │
│  Сервер определяет платформу по:                                │
│  1. api_id - зарегистрирован для iOS                            │
│  2. lang_pack = "ios"                                           │
│  3. device_model начинается с "iPhone" или "iPad"               │
│  4. system_version соответствует формату iOS версий             │
│                                                                  │
│  Возвращает iOS-специфичные спонсорские сообщения               │
└─────────────────────────────────────────────────────────────────┘
```

## Ключевые файлы

| Файл | Описание |
|------|----------|
| `submodules/MtProtoKit/Sources/MTApiEnvironment.m` | Сбор информации о платформе |
| `submodules/MtProtoKit/Sources/MTRequestMessageService.m` | Добавление initConnection wrapper |
| `submodules/TelegramCore/Sources/TelegramEngine/Messages/AdMessages.swift` | Логика получения спонсорских сообщений |
| `submodules/TelegramApi/Sources/Api39.swift` | Определение API функции getSponsoredMessages |

## Вывод

Сервер Telegram определяет, что `sponsoredMessages` вызывается с iOS через комбинацию факторов:

1. **`lang_pack = "ios"`** - главный идентификатор платформы
2. **`api_id`** - уникальный для каждого официального приложения
3. **`device_model`** - содержит названия iOS устройств (iPhone, iPad)
4. **`system_version`** - формат версии iOS

Эта информация отправляется один раз при первом запросе в сессии через `initConnection` wrapper и кэшируется сервером для последующих запросов в этой сессии.
