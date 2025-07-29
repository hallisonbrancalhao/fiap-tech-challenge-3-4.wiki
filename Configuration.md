# Configuração do Projeto

Este projeto utiliza o Firebase para backend.

## Configuração do Firebase

O projeto já contém a lógica de integração. Você precisa apenas fornecer o arquivo de configuração do seu projeto Firebase.

1.  No diretório raiz do projeto, crie a pasta `android/app/` se ela não existir.
2.  Dentro de `android/app/`, crie um arquivo chamado `google-services.json` com o conteúdo abaixo.

    *Nota: Estas são chaves de um projeto de exemplo. Para um ambiente de produção, crie seu próprio projeto no [Firebase Console](https://console.firebase.google.com/) e baixe seu próprio `google-services.json`.*

    ```json
    {
      "project_info": {
        "project_number": "858480286980",
        "project_id": "tech-challenge-3-34817",
        "storage_bucket": "tech-challenge-3-34817.firebasestorage.app"
      },
      "client": [
        {
          "client_info": {
            "mobilesdk_app_id": "1:858480286980:android:0d9c293523469755a48451",
            "android_client_info": {
              "package_name": "com.example.tech_challenge_3"
            }
          },
          "oauth_client": [],
          "api_key": [
            {
              "current_key": "AIzaSyD5TZoDTE3mkmKgFw2cXN9kIZC_-QwX08Q"
            }
          ],
          "services": {
            "appinvite_service": {
              "other_platform_oauth_client": []
            }
          }
        }
      ],
      "configuration_version": "1"
    }
    ```