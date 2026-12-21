# SC Guaraí – publicação iOS (GitHub Actions → TestFlight)

1. Crie um repositório **público** no GitHub e suba tudo deste zip (pastas `.github` e `ios`, mais os arquivos da raiz).
2. Em **Settings → Secrets and variables → Actions**, crie os 5 secrets:
   - `APP_STORE_CONNECT_KEY_IDENTIFIER`, `APP_STORE_CONNECT_ISSUER_ID`, `APP_STORE_CONNECT_PRIVATE_KEY` → os mesmos do Guia Vip (são da conta).
   - `CERTIFICATE_P12_BASE64` → o mesmo do Guia Vip, se você tiver o `.p12` guardado. Se não tiver, deixe **vazio**.
   - `CERTIFICATE_P12_PASSWORD` → a senha do `.p12`. Use uma senha **forte** (20+ caracteres): em repositório público o artifact pode ser baixado por qualquer pessoa.
3. **Actions → iOS Build (TestFlight) → Run workflow** (leva uns 10 min).
4. Só na primeira vez sem `.p12`: baixe o artifact `certificate-p12`, copie o texto para o secret `CERTIFICATE_P12_BASE64`, apague o artifact e rode de novo.
5. O build aparece no TestFlight. No App Store Connect, selecione o build na versão 1.0.0 e envie para revisão.

Notas
- O número do build é o número da execução (automático, sempre sobe).
- O perfil de provisionamento `SC Guarai App Store` é criado sozinho. O Bundle ID `com.sportclubguarai.app` precisa existir na conta.
- App só para iPhone, sem push nativo e sem permissões de câmera, microfone ou localização.
- A URL inicial usa `?shell=ios` para o site saber que está no app da loja.
