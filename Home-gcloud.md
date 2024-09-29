# およそ最初にやること
## gcloud コマンドを入れる
[公式ドキュメント](https://cloud.google.com/sdk/docs/install?hl=ja#deb)

```
# Debian/Ubuntu
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates gnupg curl
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
sudo apt-get update && sudo apt-get install google-cloud-cli
```

必要があれば操作したいリソースに応じて `google-cloud-cli-app-engine-go` など入れる

## 認証
```
gcloud auth application-default login
```

ブラウザが開いたらGCPに権限のある Google アカウントでログイン