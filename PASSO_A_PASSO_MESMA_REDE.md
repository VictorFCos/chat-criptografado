# Passo a Passo: Rodando na AWS (EC2) ou na Mesma Rede Wi-Fi

Guia direto para conectar os clientes (**Windows** e **Linux**) ao servidor usando **TLS 1.3 (Let's Encrypt)** no domínio `chatseguro-victor-michel.duckdns.org` na porta TCP `8765`.

---

## Modo Atual — Servidor na AWS Academy (EC2 Ubuntu)

Com o servidor rodando na EC2 (`python3 server.py --host 0.0.0.0 --port 8765`) e o DuckDNS apontado para o IPv4 Público atual da instância:

1. **Para conectar como Cliente (cada um da própria casa ou na faculdade):**
   - Não precisa ter `tls_certs/` nem liberar firewall na máquina do cliente.
   - **Windows:**
     ```powershell
     python client.py --name Michel
     ```
     *(Se houver cache antigo de DNS no Windows apontando para `127.0.0.1`, rode `ipconfig /flushdns`.)*
   - **Linux:**
     ```bash
     python3 client.py --name Victor
     ```

2. **Quando o código do OAuth/OIDC for atualizado no GitHub:**
   - Entrar via SSH na EC2, parar o servidor (`Ctrl+C`) e atualizar:
     ```bash
     cd ~/chat-criptografado
     git pull
     python3 server.py --host 0.0.0.0 --port 8765
     ```

3. **Quando a sessão de 4h do AWS Academy reiniciar:**
   - Ao religar a instância EC2, copie o novo **Endereço IPv4 público** no painel da AWS, atualize em https://www.duckdns.org (**update ip**) e suba o `server.py` novamente na EC2.

---

## Alternativa Local: Dica sobre o Wi-Fi da Faculdade

Algumas redes Wi-Fi universitárias bloqueiam a comunicação direta entre dois notebooks (*AP Isolation*).
- **Recomendação:** testem 10 minutos antes da apresentação.
- **Plano B imediato (funciona 100%):** se um notebook não enxergar o outro no Wi-Fi da faculdade, liguem o **roteador Wi-Fi (Hotspot 4G/5G) do celular** de um de vocês e conectem os dois notebooks nele. Assim os dois se enxergam livremente na rede local e continuam com internet para o login Google (OAuth/OIDC).

---

## Opção A — Servidor no Linux e Cliente(s) no Windows/Linux (Recomendado)

*(No Linux o firewall `ufw` já está desativado e os certificados `tls_certs/` já estão configurados.)*

### 1. Descobrir o IP Wi-Fi do notebook Linux
No terminal do Linux:
```bash
hostname -I
```
Anote o primeiro IPv4 exibido (exemplo: `192.168.1.45`).

### 2. Atualizar o IP no DuckDNS
1. Acesse https://www.duckdns.org.
2. Na linha de `chatseguro-victor-michel`, troque o campo **current ip** pelo IP anotado (ex.: `192.168.1.45`) e clique em **update ip**.

### 3. Iniciar o Servidor no Linux (escutando na rede toda)
> **Importante:** use obrigatoriamente `--host 0.0.0.0` (sem isso o servidor aceita apenas `127.0.0.1`).

```bash
python3 server.py --host 0.0.0.0 --port 8765
```

### 4. Testar se a porta `8765` está acessível a partir do Windows
No **PowerShell** do Windows (trocando pelo IP do Linux):
```powershell
Test-NetConnection -ComputerName 192.168.1.45 -Port 8765
```
Se aparecer `TcpTestSucceeded : True`, a rede e a porta `8765` estão 100% liberadas.

### 5. Conectar os Clientes
- **No Linux (outro terminal):**
  ```bash
  python3 client.py --name Victor
  ```
- **No Windows (PowerShell / CMD):**
  ```powershell
  python client.py --name Michel
  ```
  *(Se o Windows ainda estiver com o IP antigo `127.0.0.1` em cache de DNS, rode `ipconfig /flushdns` ou conecte direto passando o IP sem perder a validação do Let's Encrypt:)*
  ```powershell
  python client.py --host 192.168.1.45 --tls-hostname chatseguro-victor-michel.duckdns.org --name Michel
  ```

---

## Opção B — Servidor no Windows e Cliente(s) no Linux/Windows

Caso prefiram subir o `server.py` no notebook Windows:

### 1. Posicionar o certificado Let's Encrypt no Windows
Garanta que os dois arquivos enviados no privado estejam dentro de `tls_certs\` na pasta do projeto:
- `tls_certs\fullchain.pem`
- `tls_certs\privkey.pem`

### 2. Liberar a porta TCP `8765` no Firewall do Windows
Redes Wi-Fi de faculdade ou celular entram como **Rede Pública** no Windows, onde portas de entrada são bloqueadas por padrão. Abra o **PowerShell como Administrador** e rode uma única vez:
```powershell
New-NetFirewallRule -DisplayName "Chat Criptografado TCP 8765" -Direction Inbound -Protocol TCP -LocalPort 8765 -Action Allow
```

### 3. Descobrir o IP Wi-Fi do Windows e atualizar o DuckDNS
1. No terminal do Windows, rode:
   ```powershell
   ipconfig
   ```
   Copie o **Endereço IPv4** do adaptador *Rede sem fio (Wi-Fi)* (ex.: `192.168.1.80`).
2. Em https://www.duckdns.org, atualize `chatseguro-victor-michel` para esse IP e clique em **update ip**.

### 4. Iniciar o Servidor no Windows
```powershell
python server.py --host 0.0.0.0 --port 8765
```

### 5. Testar a porta `8765` e conectar pelo Linux
- **Testar porta `8765` no Linux** (trocando pelo IP do Windows):
  ```bash
  python3 -c "import socket; s=socket.create_connection(('192.168.1.80', 8765), 3); print('PORTA 8765 OK'); s.close()"
  ```
- **Conectar cliente no Linux:**
  ```bash
  python3 client.py --name Victor
  ```
  *(Ou sem esperar propagação de DNS:)*
  ```bash
  python3 client.py --host 192.168.1.80 --tls-hostname chatseguro-victor-michel.duckdns.org --name Victor
  ```
- **Conectar cliente no próprio Windows (outro terminal):**
  ```powershell
  python client.py --name Michel
  ```

---

## Solução Rápida de Problemas na Hora H

| Sintoma | Causa provável | Solução imediata |
|---|---|---|
| `ConnectionRefusedError` vindo do outro notebook | Servidor subiu sem `--host 0.0.0.0` ou IP antigo em cache DNS | Suba o servidor com `--host 0.0.0.0` e no cliente use `--host IP_DO_SERVIDOR --tls-hostname chatseguro-victor-michel.duckdns.org` |
| `TimeoutError` ao tentar conectar de um notebook no outro | Firewall do Windows bloqueando ou Wi-Fi da faculdade com *AP Isolation* | Libere a regra do Firewall no Windows (passo B.2) ou conectem os dois notebooks no Hotspot do celular |
| `FileNotFoundError: Certificado TLS não encontrado` | Pasta `tls_certs` sem `fullchain.pem` / `privkey.pem` | Coloque os dois arquivos `.pem` dentro de `tls_certs/` |
| `SSLCertVerificationError: Hostname mismatch` | `--tls-hostname` diferente do domínio do certificado | Use `--tls-hostname chatseguro-victor-michel.duckdns.org` |

---

## Comandos Rápidos para Demonstrar Segurança na Apresentação

1. **Mostrar que o certificado é real e emitido pelo Let's Encrypt:**
   ```bash
   openssl x509 -in tls_certs/fullchain.pem -noout -issuer -subject -dates
   ```
2. **Rodar os 5 testes automatizados de TLS 1.3 (aceita TLS 1.3 + E2E; barra TLS 1.2, hostname falso, autoassinado e TCP puro):**
   - Linux: `python3 test_tls.py`
   - Windows: `python test_tls.py`
3. **Demonstrar ao vivo o cliente recusando um hostname não autorizado:**
   - Linux: `python3 client.py --host 127.0.0.1 --tls-hostname servidor-impostor.com --name Teste`
   - Windows: `python client.py --host 127.0.0.1 --tls-hostname servidor-impostor.com --name Teste`
