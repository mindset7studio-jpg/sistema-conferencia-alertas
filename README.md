# Sistema Conferencia Alertas

Aplicativo espelho instalavel para Android com a versao mobile de alertas do Portal de Conferencia.

## O que ele faz

- Mostra alertas criticos, pendencias, ocorrencias e alertas de WhatsApp.
- Le os dados do Firebase do portal principal.
- Atualiza a conferencia do dia em tempo real enquanto o app esta aberto.

## Gerar APK pelo GitHub

1. Abra a aba **Actions** deste repositorio.
2. Rode o workflow **Build Android APK**.
3. Baixe o artifact **alertas-lite-debug-apk**.
4. Dentro dele, use o arquivo:

```text
app-debug.apk
```

Esse APK e para instalacao manual/teste. Para publicar na Google Play, gere uma versao release em `.aab`.

## Build local

Requisitos:

- Node.js 20+
- Java 17+
- Android SDK

Comandos:

```bash
npm install
npx cap add android
npx capacitor-assets generate --android
npm run build:android
```

APK gerado:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```
