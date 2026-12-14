# App Treino

Aplicativo Android em Kotlin, em estágio inicial, criado como ponto de partida para um app de treinos.

## Estado do projeto

Atualmente, o aplicativo exibe uma tela inicial com o nome **App Treino**. As funcionalidades de treino ainda serão definidas e desenvolvidas.

## Tecnologias

- Kotlin e Android SDK
- Gradle com Kotlin DSL e Gradle Wrapper
- Android 7.0 (API 24) ou superior
- JDK 17 e SDK Android com API 35 para compilação

## Como executar

1. Clone o repositório e abra a pasta no Android Studio.
2. Instale o SDK Android 35 pelo SDK Manager, caso ainda não esteja instalado.
3. Aguarde a sincronização do Gradle.
4. Selecione um emulador ou dispositivo Android e execute a configuração `app`.

Para gerar o APK de depuração pelo terminal, configure o Android SDK no ambiente e execute, na raiz do projeto:

```powershell
.\gradlew.bat assembleDebug
```

No macOS ou Linux, use `./gradlew assembleDebug`. O APK gerado fica em `app/build/outputs/apk/debug/`.

## Estrutura

- `app/src/main/java/br/com/apptreino/MainActivity.kt`: tela inicial do aplicativo.
- `app/src/main/AndroidManifest.xml`: configuração do aplicativo e da atividade principal.
- `app/build.gradle.kts`: configuração de compilação do módulo Android.
