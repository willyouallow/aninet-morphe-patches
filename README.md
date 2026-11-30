# AniNet Mod — Morphe patch bundle

Патчи для **AniNet** (`gagl.aninet.comeback`) под [Morphe](https://morphe.software/):
без рекламы, без проверки Play-лицензии, без встроенного апдейтера.

## Установка в Morphe

Одна ссылка добавляет бандл в Manager:

```
https://morphe.software/add-source?github=<ТВОЙ_ЛОГИН>/aninet-morphe-patches
```

Или вручную: Morphe Manager → Settings → System → Morphe Settings → Patch source →
`https://github.com/<ТВОЙ_ЛОГИН>/aninet-morphe-patches`

Дальше выбираешь APK AniNet 0.4.9 → патчишь → Manager сам подписывает.

## Патчи

| Патч | По умолчанию | Что делает |
|---|---|---|
| **Disable ads** | ✅ | Подменяет `AppLovinMAX.onMethodCall` — единственный диспетчер Flutter-плагина. `initialize`/`isInitialized`/`isTablet`/`getConfiguration` фейкуются, баннеры/interstitial/rewarded/MRec/app-open/native молча игнорируются. SDK не стартует, рекламного трафика нет. |
| **Disable PairIP license check** | ✅ | Убирает `LicenseClient.checkLicense()` из `Application.attachBaseContext` — иначе `System.exit(0)` на не-Play установке. |
| **Disable in-app updater** | ✅ | In-place правит два URL в `lib/arm64-v8a/libapp.so` (длина строк сохранена, ELF остаётся валидным). |
| **Harden manifest** | ✅ | `usesCleartextTraffic` удаляется, `network_security_config.xml` без cleartext, выкидываются `AD_ID`/`ACCESS_ADSERVICES_*`/`CHECK_LICENSE`. |

Плюс доступен официальный **Clone app** (выключен по умолчанию) — меняет package name,
чтобы мод ставился рядом с официальной AniNet.

## Совместимость

- Пакет: `gagl.aninet.comeback`
- Подтверждённая версия: **0.4.9 (591)**
- 0.4.7 / 0.4.8 — экспериментально
- ABI: arm64-v8a

## Что не входит

- Сжатие `.so` и мерж RU/UK локалей — это build-шаги, а не патчи.
- Правки Dart-логики (подписка, плеер) — в AOT-снапшоте `libapp.so`, dex-патчем недостижимы.

## Сборка

```bash
./gradlew :patches:build
# → patches/build/libs/patches-1.0.0.mpp
```

Нужен JDK 21 и токен GitHub со scope `read:packages` (плагин Morphe лежит в GitHub
Packages) в `~/.gradle/gradle.properties`:

```properties
gpr.user = <логин>
gpr.key  = <токен>
```

В CI это делает `.github/workflows/build.yml` — по тегу `v1.0.0` собирается `.mpp`,
прикрепляется к релизу и обновляется `patches-bundle.json`.

## Лицензия

GPLv3.
