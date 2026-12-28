# Samsa — app Android

App nativo (WebView) com o esquema corporal inteiro embutido. Funciona sem internet; a rede só é usada quando o perito pede o endereço pelas coordenadas.

- Pacote: `br.ce.samsa`
- Android 7 (API 24) ou mais novo
- O app usa o `index.html` da raiz do repositório (o workflow o copia para `app/src/main/assets/www/` antes de compilar)

## Compilação automática (GitHub Actions)

O workflow [`android.yml`](../.github/workflows/android.yml) roda a cada envio para `main` que altera o `index.html` ou esta pasta, e também pode ser disparado em **Actions → APK Android → Run workflow**.

- O APK fica em *Artifacts*, na página da execução.
- Ao criar uma tag `v*` (ex.: `git tag v1.4.0 && git push --tags`), o APK é publicado em uma **Release**.

### Assinatura

A chave de assinatura **não fica no repositório**. O workflow a lê dos *Secrets* (**Settings → Secrets and variables → Actions**):

| Secret | Conteúdo |
|---|---|
| `SAMSA_KEYSTORE_B64` | o arquivo `.keystore` em Base64 |
| `SAMSA_KEYSTORE_PASSWORD` | senha do keystore |
| `SAMSA_KEY_ALIAS` | alias da chave |
| `SAMSA_KEY_PASSWORD` | senha da chave |

Para gerar o Base64: `base64 -w0 samsa.keystore` (Linux) ou `[Convert]::ToBase64String([IO.File]::ReadAllBytes("samsa.keystore"))` (PowerShell).

Sem os Secrets, o workflow gera só o APK de depuração, que também instala. Use sempre a mesma chave: com ela, o Android atualiza o app por cima sem apagar as ocorrências gravadas.

## Compilação local (Android Studio)

1. **File → Open** e escolha esta pasta `android/`.
2. Copie o `index.html` da raiz para `app/src/main/assets/www/index.html`.
3. **Build → Build APK(s)** gera o APK de depuração.
   Para o APK assinado, crie ao lado do `build.gradle` um `keystore.properties` (ele é ignorado pelo Git):
   ```properties
   storeFile=samsa.keystore
   storePassword=...
   keyAlias=...
   keyPassword=...
   ```

## Atualizar a versão

Aumente `versionCode` e `versionName` em `app/build.gradle`.

## Permissões

| Permissão | Para quê |
|---|---|
| Internet | buscar o endereço a partir das coordenadas |
| Localização | botão GPS da ficha |
| Microfone | ditado nos campos de texto |
| Armazenamento (até o Android 9) | salvar imagens, PDF e cópias de segurança em Downloads |

Tudo é pedido na hora do uso; sem uma permissão, o app só perde a função correspondente.
