# Pulso — Hábitos

Aplicativo de hábitos em HTML, com o design Material 3 Expressive da versão original.

- `index.html`: site original, sem alterações.
- `pulso-projeto-android.zip`: código-fonte do projeto Android e do site.
- `Pulso-1.0.0-release.apk`: APK release assinado com chave de desenvolvimento, publicado sem teste em aparelho Android.

## Dados e privacidade

O aplicativo armazena hábitos, anotações e preferências localmente no navegador ou na WebView. Cada navegador e o aplicativo Android têm armazenamento separado; a importação e a exportação JSON permitem transferir dados. A tela de apoio inclui a chave Pix fornecida no arquivo original.

A página carrega bibliotecas de CDNs externas, por isso a disponibilidade de internet e dessas bibliotecas é necessária para o funcionamento completo.

## Android

O código-fonte Android usa uma WebView e mantém o HTML original. O APK release não foi testado em aparelho Android e usa uma chave de desenvolvimento, diferente da chave do APK de debug. Se você instalou o APK de debug, exporte seus dados antes de removê-lo: instalar este APK sobre o de debug não funciona por causa da assinatura diferente, e desinstalar apaga os dados locais do app.

Para compilar o projeto, use JDK, Android SDK Platform 35 e Gradle 8.10.2; a compilação de debug pode ser feita executando `gradle :app:assembleDebug` na raiz do projeto descompactado. O projeto usa `targetSdk 32` e ainda precisa ser atualizado para atender às exigências da Google Play.
