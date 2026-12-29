# Pulso — Hábitos

Aplicativo de hábitos em HTML, com o design Material 3 Expressive da versão original.

- `index.html`: site original, sem alterações.
- `pulso-projeto-android.zip`: código-fonte do projeto Android e do site.

## Dados e privacidade

O aplicativo armazena hábitos, anotações e preferências localmente no navegador ou na WebView. Cada navegador e o aplicativo Android têm armazenamento separado; a importação e a exportação JSON permitem transferir dados. A tela de apoio inclui a chave Pix fornecida no arquivo original.

A página carrega bibliotecas de CDNs externas, por isso a disponibilidade de internet e dessas bibliotecas é necessária para o funcionamento completo.

## Android

O código-fonte Android usa uma WebView e mantém o HTML original. O APK de teste gerado precisa passar por testes em aparelho Android antes de ser distribuído. Para compilar, use JDK, Android SDK Platform 35 e Gradle 8.10.2, executando `gradle :app:assembleDebug` na raiz do projeto descompactado.
