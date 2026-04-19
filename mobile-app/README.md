# Controle de Gastos - App Mobile

Este é o projeto Cordova para o app de controle de gastos, preparado para publicação na Apple App Store e Google Play Store.

## Pré-requisitos

- Node.js (versão 14 ou superior)
- Cordova CLI: `npm install -g cordova`
- Para iOS: macOS com Xcode
- Para Android: Android SDK

## Configuração do Projeto

1. Instale o Node.js de https://nodejs.org/

2. Instale o Cordova globalmente:
   ```
   npm install -g cordova
   ```

3. Adicione as plataformas:
   ```
   cordova platform add ios
   cordova platform add android
   ```

4. Instale plugins necessários (se houver):
   ```
   cordova plugin add cordova-plugin-whitelist
   ```

## Build para Android

1. Configure o Android SDK no seu sistema.

2. Build o projeto:
   ```
   cordova build android
   ```

3. Para release:
   ```
   cordova build android --release
   ```

4. Assine o APK com sua chave.

## Build para iOS

1. No macOS com Xcode instalado.

2. Build o projeto:
   ```
   cordova build ios
   ```

3. Abra o projeto no Xcode:
   ```
   open platforms/ios/Controle de Gastos.xcworkspace
   ```

4. Configure o provisioning profile e assine o app.

## Publicação

- **Google Play Store**: Faça upload do APK assinado.
- **Apple App Store**: Faça upload via Xcode ou Application Loader.

## Notas

- Certifique-se de ter contas de desenvolvedor para ambas as plataformas.
- Teste o app em dispositivos reais antes de publicar.
- Atualize o config.xml com informações corretas do app (ID, versão, etc.).