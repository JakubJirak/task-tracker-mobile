# Task Tracker – mobilní aplikace

Mobilní verze osobního task trackeru, který umí sledovat i celé projekty: úkoly, události,
školní termíny, projekty s podprojekty a vlastní barevné tagy. Postavená na Expo a React Native.

| Část | Repozitář |
| --- | --- |
| Mobilní aplikace | tento repozitář |
| API (Laravel) | [task-tracker-backend](https://github.com/JakubJirak/task-tracker-backend) |
| Web (Vue) | [task-tracker-frontend](https://github.com/JakubJirak/task-tracker-frontend) |

## Vlastní deploy

Aplikace potřebuje běžící API, nejdřív ho tedy nasaďte podle
[návodu v backendu](https://github.com/JakubJirak/task-tracker-backend#vlastní-deploy).
Samotnou aplikaci sestaví [EAS Build](https://docs.expo.dev/build/introduction/), stačí účet
na Expo.

1. Stáhněte projekt a přihlaste se:

   ```sh
   git clone https://github.com/JakubJirak/task-tracker-mobile.git
   cd task-tracker-mobile
   bun install
   npm install -g eas-cli
   eas login
   ```

2. V `app.json` smažte `extra.eas.projectId` (patří původnímu projektu) a založte vlastní:

   ```sh
   eas init
   ```

3. Nastavte adresu svého API. Musí začínat `https://` a končit `/api`:

   ```sh
   eas env:set --name EXPO_PUBLIC_API_URL --value https://tasks.example.com/api \
     --environment preview --visibility plaintext
   ```

4. Sestavte APK a nainstalujte ho z odkazu, který příkaz vypíše:

   ```sh
   eas build --platform android --profile preview
   ```

## Lokální vývoj

Potřebujete [Bun](https://bun.sh), Android Studio nebo Xcode a
[backend spuštěný lokálně](https://github.com/JakubJirak/task-tracker-backend#lokální-vývoj).

```sh
bun install
cp .env.example .env.local
npx expo run:android   # nebo run:ios
```

Na telefonu `localhost` znamená telefon, ne počítač. Do `.env.local` proto dejte IP adresu
počítače v místní síti a backend spusťte přes `php artisan serve --host=0.0.0.0`.

Klient v `src/client` se generuje z `api.json` příkazem `bun run openapi-ts`.
