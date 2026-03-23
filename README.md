# nginx-invidious-casaos

Configuração para hospedar uma instância do [Invidious](https://invidious.io/) (frontend alternativo para o YouTube) usando Docker via CasaOS, com Nginx como proxy reverso e exposição pública via Cloudflare Tunnel.

## Arquitetura

```
Internet
   |
Cloudflare Tunnel (cloudflared)
   |
localhost:9080
   |
Nginx (proxy reverso) — porta 80 interna
   |
Invidious — porta 3000
   |
invidious-companion  +  PostgreSQL 14
```

- **Cloudflare Tunnel**: expõe a instância na internet sem abrir portas no roteador, apontando para `localhost:9080`
- **Nginx**: recebe as requisições na porta 9080 e repassa para o Invidious na porta 3000, com suporte a vídeos longos (timeout de 300s) e buffering desabilitado
- **Invidious**: frontend de código aberto para o YouTube
- **invidious-companion**: serviço auxiliar que gerencia a extração de streams via `youtubei.js`
- **PostgreSQL 14**: banco de dados para contas, preferências e cache do Invidious

## Arquivos

| Arquivo | Descrição |
|---|---|
| `docker-compose.yaml` | Define todos os containers (Invidious, companion, PostgreSQL, Nginx) na rede `invidious` |
| `nginx.conf` | Configuração do Nginx como proxy reverso para o Invidious |
| `invidious.service` | Unit file systemd para o `cloudflared`, iniciando o tunnel automaticamente |

## Pré-requisitos

- [CasaOS](https://casaos.io/) instalado
- Docker e Docker Compose disponíveis
- [`cloudflared`](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) instalado no host
- Um tunnel configurado na conta Cloudflare (ou uso do tunnel rápido via `--url`)

## Instalação

### 1. Subir os containers via CasaOS

Importe o `docker-compose.yaml` na interface do CasaOS ou rode diretamente:

```bash
docker compose up -d
```

### 2. Copiar a configuração do Nginx

```bash
sudo mkdir -p /DATA/AppData/invidious
sudo cp nginx.conf /DATA/AppData/invidious/nginx.conf
```

O container do Nginx monta esse arquivo em `/etc/nginx/conf.d/default.conf`.

### 3. Configurar o serviço do Cloudflare Tunnel

Edite `invidious.service` e ajuste o campo `User` para o seu usuário do sistema, se necessário.

```bash
sudo cp invidious.service /etc/systemd/system/invidious.service
sudo systemctl daemon-reload
sudo systemctl enable --now invidious.service
```

Verificar status:

```bash
sudo systemctl status invidious.service
```

O `cloudflared` vai exibir nos logs a URL pública gerada (ex: `https://xxxx.trycloudflare.com`) caso esteja usando tunnel rápido sem domínio próprio.

## Configuracao de volumes esperados

| Caminho no host | Uso |
|---|---|
| `/DATA/AppData/invidious/nginx.conf` | Configuração do Nginx |
| `/DATA/AppData/invidious/js` | Cache do `youtubei.js` usado pelo companion |
| `/DATA/AppData/nginx/config/sql` | Scripts SQL opcionais |

## Segredos e chaves

Os valores abaixo estão definidos no `docker-compose.yaml` e devem ser trocados em produção:

| Variável | Descrição |
|---|---|
| `SERVER_SECRET_KEY` | Chave secreta compartilhada entre Invidious e companion |
| `invidious_companion_key` | Deve ser igual ao `SERVER_SECRET_KEY` |
| `hmac_key` | Chave HMAC para assinatura de URLs do Invidious |
| `POSTGRES_PASSWORD` | Senha do banco de dados |

## Rede Docker

Todos os containers estão na rede Docker `invidious`, permitindo comunicação interna pelo nome do serviço (ex: `http://invidious:3000`). Nenhuma porta do Invidious ou do banco é exposta diretamente no host — apenas a porta `9080` do Nginx.
