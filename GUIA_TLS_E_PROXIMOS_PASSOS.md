# Guia da Camada TLS 1.3 e Próximos Passos (OAuth 2.0 / OIDC)

Este documento resume o que foi implementado na camada de transporte **TLS 1.3 com Let's Encrypt** (compatível com **Python 3.9+** em Windows e Linux) e orienta como configurar os certificados localmente, executar os testes e integrar a próxima etapa de **OAuth 2.0 / OpenID Connect (Google)**.

---

## 1. O que foi feito (Camada TLS 1.3)

1. **Certificado X.509 real emitido pelo Let's Encrypt:**
   - Domínio configurado via DuckDNS (`DNS-01`): `chatseguro-victor-michel.duckdns.org` (apontando por padrão para `127.0.0.1`).
   - Emitido pela AC oficial **Let's Encrypt**, validado nativamente pelas autoridades certificadoras do Windows e do Linux sem precisar confiar em certificado autoassinado no TLS.

2. **Novo módulo `tls_config.py`:**
   - `create_server_tls_context()`: cria contexto `PROTOCOL_TLS_SERVER` travado exclusivamente em **TLS 1.3** (`minimum_version = maximum_version = TLSv1_3`), carregando `tls_certs/fullchain.pem` e `tls_certs/privkey.pem`.
   - `create_client_tls_context()`: usa `ssl.create_default_context(SERVER_AUTH)` (lê automaticamente a *Certificate Store* nativa do Windows e o `/etc/ssl/certs` do Linux, com fallback para `certifi`), exigindo `CERT_REQUIRED`, `check_hostname = True` e **TLS 1.3**.
   - `get_tls_summary()` e `install_tls_error_handler()`: registram nos logs a versão (`TLSv1.3`) e a *cipher suite* negociada (ex.: `TLS_AES_256_GCM_SHA384`) e exibem avisos limpos de 1 linha quando conexões inválidas são rejeitadas.

3. **Integração em `server.py` e `client.py` (Defesa em Profundidade):**
   - O `server.py` agora escuta sob **TLS 1.3** (`--tls-cert` e `--tls-key`), mantendo `certs/server.crt` e `certs/server.key` (RSA 2048) para a assinatura `RSA-PSS` interna do `SERVER_HELLO` e das mensagens administrativas (conforme exigido na seção 2.3 do enunciado).
   - O `client.py` conecta por padrão em `chatseguro-victor-michel.duckdns.org`, valida a cadeia do Let's Encrypt + hostname no TLS 1.3 e, em seguida, executa todo o protocolo E2E (`CLIENT_HELLO`, `SERVER_HELLO`, `X25519`, `HKDF-SHA256` e `AES-128-GCM`) dentro do túnel cifrado.

4. **Testes automatizados (`test_tls.py` e `test_framing.py`):**
   - `test_tls.py` valida automaticamente:
     1. Emissor `Let's Encrypt`, negociação `TLSv1.3` + `AES-GCM` e chat E2E completo entre `Alice` e `Bob`;
     2. Bloqueio de tentativa de *downgrade* para `TLS 1.2`;
     3. Bloqueio de hostname divergente (`SSLCertVerificationError`);
     4. Rejeição de servidor TLS usando certificado autoassinado;
     5. Rejeição de cliente em TCP puro (sem TLS).

5. **Proteção de segredos (`.gitignore`):**
   - Configurado para bloquear `tls_certs/`, `*privkey*.pem`, `*.key`, `*.ini`, `.venv/`, `.env` e `*client_secret*.json` (já protegendo também as futuras credenciais do Google OAuth).

---

## 2. Preparação Inicial (Colocando os Certificados na Pasta)

Por segurança, os arquivos `fullchain.pem` e `privkey.pem` do Let's Encrypt **não vão para o GitHub** — eles são enviados separadamente no privado.

Ao receber os dois arquivos (`fullchain.pem` e `privkey.pem`), crie a pasta `tls_certs` na raiz do projeto e coloque os dois arquivos dentro dela:

```text
chat-criptografado/
├── tls_certs/
│   ├── fullchain.pem
│   └── privkey.pem
├── certs/
│   ├── server.crt
│   └── server.key
├── server.py
├── client.py
├── tls_config.py
└── ...
```

### No Windows (PowerShell ou CMD)

```powershell
# Na pasta raiz do projeto:
mkdir tls_certs
# Copie fullchain.pem e privkey.pem recebidos para dentro de .\tls_certs\
```

### No Linux (Bash)

```bash
mkdir -p tls_certs
# Copie fullchain.pem e privkey.pem para ./tls_certs/ e restrinja permissão da chave:
chmod 600 tls_certs/privkey.pem
```

---

## 3. Comandos Importantes (Windows e Linux)

### 3.1. Rodar a bateria de testes automatizados

**Windows (PowerShell / CMD):**
```powershell
python test_tls.py
python test_protocol.py
python test_replay.py
python test_recipient_only.py
python test_security.py
```

**Linux (Bash):**
```bash
python3 test_tls.py
python3 test_protocol.py
python3 test_replay.py
python3 test_recipient_only.py
python3 test_security.py
```

### 3.2. Rodar o Servidor e Múltiplos Clientes na Mesma Máquina (`127.0.0.1`)

*(O domínio `chatseguro-victor-michel.duckdns.org` já aponta para `127.0.0.1` no DNS.)*

**Windows (abra 3 terminais PowerShell/CMD):**
```powershell
# Terminal 1 - Servidor
python server.py

# Terminal 2 - Cliente 1
python client.py --name Alice

# Terminal 3 - Cliente 2
python client.py --name Bob
```
*(Se estiver sem internet no momento do teste local, adicione `--host 127.0.0.1` no cliente: ele continuará validando o hostname `chatseguro-victor-michel.duckdns.org` no certificado.)*

**Linux (abra 3 terminais):**
```bash
# Terminal 1 - Servidor
python3 server.py

# Terminal 2 - Cliente 1
python3 client.py --name Alice

# Terminal 3 - Cliente 2
python3 client.py --name Bob
```

### 3.3. Rodar em 2 Notebooks Diferentes no Mesmo Wi-Fi (Apresentação)

Se um notebook for o servidor (ex.: IP Wi-Fi `192.168.1.50`) e o outro for o cliente:

1. **No notebook do Servidor:**
   - Windows: `python server.py --host 0.0.0.0`
   - Linux: `python3 server.py --host 0.0.0.0`
2. **No notebook do Cliente** (conecta direto no IP da rede local mas continua exigindo o certificado Let's Encrypt válido para `chatseguro-victor-michel.duckdns.org`, sem depender de propagação DNS):
   - Windows: `python client.py --host 192.168.1.50 --tls-hostname chatseguro-victor-michel.duckdns.org --name Bob`
   - Linux: `python3 client.py --host 192.168.1.50 --tls-hostname chatseguro-victor-michel.duckdns.org --name Bob`

### 3.4. Comandos Úteis para Mostrar na Apresentação ao Professor

- **Demonstrar rejeição de hostname inválido pelo cliente:**
  - Windows: `python client.py --host 127.0.0.1 --tls-hostname servidor-falso.com --name Teste`
  - Linux: `python3 client.py --host 127.0.0.1 --tls-hostname servidor-falso.com --name Teste`
- **Mostrar detalhes do certificado emitido pelo Let's Encrypt (Linux / Git Bash):**
  ```bash
  openssl x509 -in tls_certs/fullchain.pem -noout -issuer -subject -dates
  ```

---

## 4. Como Prosseguir com a Parte de OAuth 2.0 / OIDC (Google)

Pelo enunciado do TP4, a ordem exata da conexão deve ficar assim:

```text
1. Cliente → Servidor: Conexão TLS 1.3                 [JÁ PRONTO]
2. Cliente → Servidor: Envio do ID Token Google (JWT)  [IMPLEMENTAR]
3. Servidor → Cliente: Confirmação OK (ou desconecta)  [IMPLEMENTAR]
4. Cliente ↔ Servidor: CLIENT_HELLO / SERVER_HELLO     [JÁ PRONTO]
5. Clientes ↔ Servidor: Troca de chaves e DATA E2E     [JÁ PRONTO]
```

### Passo a passo recomendado para encaixar o OIDC sem quebrar o E2E nem o TLS

1. **Criar credencial OAuth no Google Cloud Console:**
   - Em *APIs & Services → Credentials*, criar um **OAuth 2.0 Client ID** do tipo **Desktop App** (permite callback local `http://127.0.0.1:<porta>` com **Authorization Code + PKCE**).
   - Configurar a *OAuth Consent Screen* (se ficar em modo *Testing*, adicionar os e-mails Google da dupla e do professor em *Test users*).
   - Nunca versionar o `client_secret*.json` no Git (já está bloqueado no `.gitignore`).

2. **Novos tipos de frame em `protocol.py` (avisar ao alterar):**
   - Sugestão: adicionar em `FrameType`:
     - `AUTH_TOKEN = 0x07` (cliente envia o JWT `id_token` em UTF-8 usando `pack_field`)
     - `AUTH_OK = 0x08` (servidor confirma autenticação antes do `CLIENT_HELLO`)

3. **No Cliente (`client.py` + módulo auxiliar ex.: `oidc_client.py`):**
   - Realizar o login no navegador usando **Authorization Code + PKCE** com `scope="openid email profile"`, obtendo o `id_token` e guardando o dicionário exigido no enunciado:
     ```python
     self.auth = {
         "id_token": id_token,
         "email": claims["email"],
         "google_sub": claims["sub"],
     }
     ```
   - Em `SecureClient.connect()` (logo **depois** do log `"Túnel TLS autenticado..."` e **antes** do `pack_client_hello`):
     1. Enviar o frame `AUTH_TOKEN` com o `id_token`;
     2. Aguardar o frame `AUTH_OK` do servidor;
     3. Prosseguir normalmente para o `CLIENT_HELLO`.
   - **Dica para a demonstração:** criar uma flag como `--no-auth` ou `--fake-token` no `client.py` para conseguir demonstrar facilmente ao professor um cliente não autenticado sendo recusado pelo servidor!

4. **No Servidor (`server.py` + módulo auxiliar ex.: `oidc_verifier.py`):**
   - Em `ClientSession` (`server.py`), adicionar os campos pedidos no enunciado:
     ```python
     google_sub: str = ""
     email: str = ""
     ```
   - Em `SecureRelayServer.handle_client()` (logo **depois** de validar o túnel `TLSv1.3` e **antes** de chamar `await self.perform_handshake(reader, writer)`):
     1. Ler o primeiro frame (`recv_frame`) exigindo que seja `AUTH_TOKEN`;
     2. Validar o JWT `id_token` buscando as chaves públicas **JWKS do Google** (`https://www.googleapis.com/oauth2/v3/certs`), conferindo obrigatoriamente:
        - Assinatura criptográfica do JWT;
        - `iss` em `("https://accounts.google.com", "accounts.google.com")`;
        - `aud` igual ao `CLIENT_ID` da aplicação registrada no Google;
        - `exp` (não expirado) e `iat` (emitido recentemente);
        - `nonce` (se enviado na requisição OIDC);
        - `email_verified` igual a `True`;
     3. Se qualquer verificação falhar (ou se o cliente pular direto para `CLIENT_HELLO` sem token): registrar no log a rejeição de usuário não autenticado e fechar o `writer` imediatamente;
     4. Se for válido: enviar `AUTH_OK`, executar `perform_handshake()` e preencher `session.google_sub` e `session.email`.
