# Stardew Valley (AP 2025 — Group 53)

A multiplayer Stardew Valley-inspired 2D farming and life-simulation game built with Java and LibGDX for the Advanced Programming (2025) course at Sharif University of Technology.

بازی دوبعدی الهام‌گرفته از Stardew Valley با قابلیت چندنفره، ساخته‌شده با Java و LibGDX برای درس برنامه‌سازی پیشرفته (۲۰۲۵) دانشگاه صنعتی شریف.

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![LibGDX](https://img.shields.io/badge/LibGDX-Game_Engine-E74A45?logo=libgdx&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-Multi--Module-02303A?logo=gradle&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-Shaders-5586A4?logo=opengl&logoColor=white)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

## English

### Overview

This repository is a fork of [`advanced-programming-sut-2025/advanced-programming-phase-1-group-53`](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-53), developed by **Group 53** during the Spring 2025 Advanced Programming course at Sharif University of Technology (created via GitHub Classroom).

Built on a multi-module **LibGDX** (`core` + `lwjgl3`) architecture targeting **Java 17**, the project combines farming, foraging, fishing, animal husbandry, crafting, cooking, NPC interactions, and networked multiplayer lobbies with in-game messaging.

### Features & Highlights

- **Farming & World Simulation** — Seasonal Pelican Town maps (`Spring`, `Summer`, `Fall`, `Winter`), `Farm`, `GreenHouse`, `House`, `Lake`, `Mine`, and `Shop` buildings, plus dynamic `DateAndTime`, `Season`, and `WeatherType` systems.
- **Agriculture, Foraging & Animals** — Plantable and foraging crops, trees, minerals, fruit, sprinklers, scarecrows, bombs, farm animals (chicken, cow, goat, sheep, duck, pig, rabbit, dinosaur), coops and barns (standard, big, deluxe), and animal products.
- **Crafting, Artisan Goods & Cooking** — Artisan machines (`Furnace`, `Keg`, `Loom`, `Preserves Jar`, `Cheese Press`, `Mayonnaise Machine`, `Oil Maker`, `Fish Smoker`, `Dehydrator`, `Charcoal Kiln`, `Bee House`), recipes, food buffs, refrigerator storage, and shipping bin economy.
- **Skills, Shops & Fishing** — Dedicated ability modules (`NormalFarming`, `GreenhouseFarming`, `DairyFarming`, `Fishing`, `Cooking`, `CraftingAndArtisan`, `Shopping`), energy tracking, backpack/tool upgrades, fish species, mini-game, and rankings.
- **NPCs & Language Model Integration** — NPC dialogue generation via `DialogueGenerator`, `HttpLanguageModel`, and `LanguageModelAsync`.
- **Accounts, Lobbies & Messaging** — Signup, login, password recovery, profile management, JWT support (`jjwt`), network lobby/exit menus (`LobbyController`, `NetMainMenuController`, `NetPersonalInfoController`, `NetSignupController`, `NetExitMenu`), chat/election models, and text/audio messenger screens (`TextMessageScreen`, `AudioMessageScreen`).
- **Graphics & Serialization** — LibGDX with Box2D, gdx-ai, GLSL shader files, and JSON serialization via Gson and Jackson.

### Project Structure

Representative layout of the main modules and packages present in the repository (707 files total):

```text
Stardew-Valley/
├── assets/
│   ├── AnimalProducts/         # Eggs, milk, wool, truffle, duck feather, etc.
│   ├── Animals/                # Animal sprites and ShowAnimals variants
│   ├── Buffs/                  # Skill and max-energy buff icons
│   ├── Buildings/              # Seasonal Pelican Town maps, greenhouse, lake
│   ├── CoopAndBarn/            # Coop/Barn/Big/Deluxe sprites
│   ├── Craftables/             # Artisan machines, sprinklers, scarecrows, bombs
│   └── Fishes/                 # Fish sprites
├── core/
│   ├── build.gradle
│   └── src/main/java/com/stardew/
│       ├── Main.java
│       ├── Controllers/
│       │   ├── InGameControllers/   # Ability, Cheat, Cooking, Coop, Crafting, Inventory, Map, MiniGame, Ocean, Rankings, Refrigerator, Selling, Shop
│       │   ├── NetworkControllers/  # Lobby, NetMainMenu, NetPersonalInfo, NetSignup
│       │   └── ...                  # LoginRegister, SignUp, MainMenu, GameMenu, Movement, Profile, Share, PersonalInfo
│       ├── Enums/                   # Season, WeatherType, FishKind, TileKind, ToolLevel, BackpackLevel, ShopNames, commands
│       ├── Messengers/MessageMenus/ # AudioMessageScreen, Messenger, TextMessageScreen
│       ├── Models/
│       │   ├── Abilities/           # Farming, Fishing, Cooking, CraftingAndArtisan, DairyFarming, Shopping
│       │   ├── Game/                # App, Game, GameAssetManager, Player
│       │   ├── Items/               # Buildings/, CraftAbleAndArtisan/, Foragings/, Animal, Tool, Fish, Food, etc.
│       │   ├── NPC/                 # NPC, DialogueGenerator, HttpLanguageModel, LanguageModelAsync
│       │   └── ...                  # Farm, GameMap, Tile, DateAndTime, Energy, Friendship, Lobby, ChatMessage, Election
│       └── Views/NetworkMenus/      # NetExitMenu (and related view packages)
├── lwjgl3/
│   └── build.gradle                 # Desktop launcher (com.stardew.lwjgl3.Lwjgl3Launcher) & JAR packaging tasks
├── build.gradle
└── settings.gradle                  # Includes 'lwjgl3' and 'core'
```

### Prerequisites & Build / Run

- **JDK 17** (`sourceCompatibility = 17` and `compileJava.options.release.set(17)` in `lwjgl3/build.gradle`)
- **Gradle** (or run from IntelliJ IDEA using the included `.run/` templates)

```bash
# Run the desktop client (working directory is automatically set to assets/)
./gradlew lwjgl3:run

# On Windows
gradlew.bat lwjgl3:run

# Package a cross-platform runnable JAR
./gradlew lwjgl3:jar

# Platform-specific JARs
./gradlew lwjgl3:jarLinux
./gradlew lwjgl3:jarMac
```

> Note: A `generateAssetList` Gradle task runs automatically before `processResources` to regenerate `assets/assets.txt`.

### Key Dependencies

- **LibGDX**: `gdx`, `gdx-ai`, `gdx-box2d`, `gdx-backend-lwjgl3`
- **Serialization**: `com.google.code.gson:gson:2.10.1`, `com.fasterxml.jackson.core:jackson-databind:2.15.2`
- **Auth / Tokens**: `io.jsonwebtoken:jjwt-{api,impl,jackson}:0.11.5`
- **Packaging**: `io.github.fourlastor:construo:1.7.1` (plus optional GraalVM Native Image support)

### Credits

- **Course**: Advanced Programming (Spring 2025), Sharif University of Technology
- **Original Repository**: [`advanced-programming-sut-2025/advanced-programming-phase-1-group-53`](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-53)
- **Group 53 Contributors** (seen in repository history): `Hosenberg-dotcom`, `iliajabbari`, `sadranosaurusrex` (plus `Khosro` referenced in commit notes)
- **Sadra's contributions** (from commit history): Messaging interfaces, `NetExitMenu` for phase 3, lobby join fix, and refresh button in the lobby window.

---

<a id="persian"></a>
<div dir="rtl">

## فارسی

### معرفی

این مخزن یک فورک از [`advanced-programming-sut-2025/advanced-programming-phase-1-group-53`](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-53) است که توسط **گروه ۵۳** در درس برنامه‌سازی پیشرفته (بهار ۲۰۲۵) دانشگاه صنعتی شریف از طریق GitHub Classroom توسعه داده شده است.

پروژه بر پایه معماری چندماژوله **LibGDX** (`core` و `lwjgl3`) و **Java 17** پیاده‌سازی شده و مجموعه‌ای از سیستم‌های کشاورزی، جمع‌آوری منابع، ماهیگیری، دامداری، ساخت‌وساز، آشپزی، تعامل با NPCها و لابی چندنفره با قابلیت پیام‌رسانی را در بر می‌گیرد.

### ویژگی‌ها و قابلیت‌ها

- **کشاورزی و شبیه‌سازی جهان** — نقشه‌های فصلی Pelican Town (`Spring`، `Summer`، `Fall`، `Winter`)، ساختمان‌های `Farm`، `GreenHouse`، `House`، `Lake`، `Mine` و `Shop` همراه با سیستم‌های `DateAndTime`، `Season` و `WeatherType`.
- **زراعت، جمع‌آوری و دامداری** — محصولات کاشتنی و وحشی، درختان، مواد معدنی، آبپاش‌ها، مترسک‌ها، بمب‌ها، حیوانات مزرعه (مرغ، گاو، بز، گوسفند، اردک، خوک، خرگوش، دایناسور)، مرغدانی و طویله در سه سطح و محصولات دامی.
- **ساخت‌وساز، فرآورده‌های صنعتی و آشپزی** — ماشین‌آلات فرآوری (`Furnace`، `Keg`، `Loom`، `Preserves Jar`، `Cheese Press`، `Mayonnaise Machine`، `Oil Maker`، `Fish Smoker`، `Dehydrator`، `Charcoal Kiln`، `Bee House`)، دستورپخت‌ها، باف غذا، یخچال و سطل فروش (`ShippingBin`).
- **مهارت‌ها، فروشگاه‌ها و ماهیگیری** — ماژول‌های مهارت (`NormalFarming`، `GreenhouseFarming`، `DairyFarming`، `Fishing`، `Cooking`، `CraftingAndArtisan`، `Shopping`)، سیستم انرژی، ارتقای کوله‌پشتی و ابزارها، انواع ماهی، مینی‌گیم و رتبه‌بندی.
- **NPCها و اتصال به مدل زبانی** — تولید دیالوگ از طریق `DialogueGenerator`، `HttpLanguageModel` و `LanguageModelAsync`.
- **حساب کاربری، لابی و پیام‌رسانی** — ثبت‌نام، ورود، بازیابی رمز عبور، مدیریت پروفایل، پشتیبانی از JWT (`jjwt`)، منوهای شبکه‌ای (`LobbyController`، `NetMainMenuController`، `NetPersonalInfoController`، `NetSignupController`، `NetExitMenu`)، مدل‌های چت و رأی‌گیری و صفحات پیام متنی و صوتی (`TextMessageScreen`، `AudioMessageScreen`).
- **گرافیک و سریال‌سازی** — استفاده از LibGDX، Box2D، gdx-ai، شیدرهای GLSL و کتابخانه‌های Gson و Jackson.

### ساختار پروژه

نمایی از ماژول‌ها و پکیج‌های اصلی موجود در مخزن (مجموعاً ۷۰۷ فایل):

<div dir="ltr">

```text
Stardew-Valley/
├── assets/
│   ├── AnimalProducts/         # تخم‌مرغ، شیر، پشم، ترافل، پر اردک و...
│   ├── Animals/                # اسپرایت حیوانات و ShowAnimals
│   ├── Buffs/                  # آیکون مهارت‌ها و باف حداکثر انرژی
│   ├── Buildings/              # نقشه‌های فصلی Pelican Town، گلخانه و دریاچه
│   ├── CoopAndBarn/            # اسپرایت‌های Coop و Barn در سطوح مختلف
│   ├── Craftables/             # دستگاه‌های فرآوری، آبپاش، مترسک و بمب
│   └── Fishes/                 # اسپرایت ماهی‌ها
├── core/
│   ├── build.gradle
│   └── src/main/java/com/stardew/
│       ├── Main.java
│       ├── Controllers/
│       │   ├── InGameControllers/   # Ability, Cheat, Cooking, Coop, Crafting, Inventory, Map, MiniGame, Ocean, Rankings, Refrigerator, Selling, Shop
│       │   ├── NetworkControllers/  # Lobby, NetMainMenu, NetPersonalInfo, NetSignup
│       │   └── ...                  # LoginRegister, SignUp, MainMenu, GameMenu, Movement, Profile, Share, PersonalInfo
│       ├── Enums/                   # Season, WeatherType, FishKind, TileKind, ToolLevel, BackpackLevel, ShopNames, commands
│       ├── Messengers/MessageMenus/ # AudioMessageScreen, Messenger, TextMessageScreen
│       ├── Models/
│       │   ├── Abilities/           # Farming, Fishing, Cooking, CraftingAndArtisan, DairyFarming, Shopping
│       │   ├── Game/                # App, Game, GameAssetManager, Player
│       │   ├── Items/               # Buildings/, CraftAbleAndArtisan/, Foragings/, Animal, Tool, Fish, Food, etc.
│       │   ├── NPC/                 # NPC, DialogueGenerator, HttpLanguageModel, LanguageModelAsync
│       │   └── ...                  # Farm, GameMap, Tile, DateAndTime, Energy, Friendship, Lobby, ChatMessage, Election
│       └── Views/NetworkMenus/      # NetExitMenu (و سایر پکیج‌های View)
├── lwjgl3/
│   └── build.gradle                 # لانچر دسکتاپ (com.stardew.lwjgl3.Lwjgl3Launcher) و تسک‌های ساخت JAR
├── build.gradle
└── settings.gradle                  # شامل ماژول‌های 'lwjgl3' و 'core'
```

</div>

### پیش‌نیازها و اجرا

- **JDK 17** (`sourceCompatibility = 17` و `release.set(17)` در `lwjgl3/build.gradle`)
- **Gradle** (یا اجرا از طریق IntelliJ IDEA با فایل‌های `.run/`)

<div dir="ltr">

```bash
# اجرای نسخه دسکتاپ (مسیر کاری به‌صورت خودکار روی assets/ تنظیم می‌شود)
./gradlew lwjgl3:run

# اجرا در ویندوز
gradlew.bat lwjgl3:run

# ساخت فایل JAR قابل اجرا (چندپلتفرمه)
./gradlew lwjgl3:jar

# ساخت JAR مخصوص لینوکس یا مک
./gradlew lwjgl3:jarLinux
./gradlew lwjgl3:jarMac
```

</div>

> نکته: تسک `generateAssetList` پیش از `processResources` اجرا می‌شود و فایل `assets/assets.txt` را تولید می‌کند.

### وابستگی‌های کلیدی

- **LibGDX**: `gdx`، `gdx-ai`، `gdx-box2d`، `gdx-backend-lwjgl3`
- **سریال‌سازی**: `com.google.code.gson:gson:2.10.1` و `com.fasterxml.jackson.core:jackson-databind:2.15.2`
- **احراز هویت**: `io.jsonwebtoken:jjwt-{api,impl,jackson}:0.11.5`
- **بسته‌بندی**: `io.github.fourlastor:construo:1.7.1` (همراه با پشتیبانی اختیاری از GraalVM Native Image)

### منابع و سازندگان

- **درس**: برنامه‌سازی پیشرفته (بهار ۲۰۲۵)، دانشگاه صنعتی شریف
- **مخزن اصلی**: [`advanced-programming-sut-2025/advanced-programming-phase-1-group-53`](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-53)
- **مشارکت‌کنندگان گروه ۵۳** (ثبت‌شده در تاریخچه کامیت‌ها): `Hosenberg-dotcom`، `iliajabbari` و `sadranosaurusrex` (همچنین نام `Khosro` در توضیحات یکی از کامیت‌ها آمده است)
- **مشارکت‌های صدرا** (بر اساس تاریخچه کامیت‌ها): افزودن رابط‌های ارسال پیام، پیاده‌سازی `NetExitMenu` برای فاز ۳، رفع خطای پیوستن به لابی و افزودن دکمه به‌روزرسانی (Refresh) به پنجره لابی.

</div>

---

Maintained by [@sadranosaurusrex](https://github.com/sadranosaurusrex)
