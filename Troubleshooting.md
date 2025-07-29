# Troubleshooting

Encontrou algum problema? Veja algumas soluções comuns.

1.  **Erro de compilação Android (Build Failed):**
    -   Verifique se o arquivo `google-services.json` está no local correto (`android/app/google-services.json`).
    -   Execute `flutter clean` e depois `flutter pub get`.
    -   Confirme se o Android SDK está instalado e as variáveis de ambiente (`ANDROID_HOME`) estão configuradas corretamente.

2.  **Erro de autenticação (Authentication Failed):**
    -   Verifique se o dispositivo ou emulador possui conexão com a internet.
    -   Confirme se o `google-services.json` corresponde ao seu projeto Firebase e se o método de autenticação (Email/Senha) está ativado no Console do Firebase.

3.  **Erro de permissão (Permission Denied):**
    -   Verifique se o `AndroidManifest.xml` contém a permissão de acesso à internet.
    -   Para upload de comprovantes, garanta que as permissões de câmera e/ou galeria foram solicitadas e concedidas pelo usuário no dispositivo.