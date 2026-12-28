# Deploy

O site fica na Vercel. O backend e o banco ficam numa VPS Ubuntu com Docker.

Nenhum dos dois containers publica porta no host. O Postgres só existe na rede
do projeto, e o backend só é alcançável pelo Caddy, pela rede externa `edge`.
O `docker-compose.yml` da raiz é outra coisa: só o Postgres de desenvolvimento.

## Dia a dia

Merge na `main` → `CI` → `Deploy`, sem passo manual. O deploy também pode ser
disparado na aba Actions do GitHub.

O CI executa a cópia do script em `/usr/local/bin`. Se `deploy-enem.sh` mudar,
repita o `install` do passo 4 abaixo.

## Primeira instalação

1. Suba o Caddy, compartilhado com os outros projetos da VPS. Pule se ele já
   existir, para não sobrescrever o `Caddyfile`:
   ```bash
   docker network create edge
   scp -r deploy/edge vps:/opt/edge
   ssh vps 'docker compose -f /opt/edge/docker-compose.yml up -d'
   ```
2. Aponte o DNS do domínio para a VPS e adicione um bloco no
   `/opt/edge/Caddyfile` com o `container_name` do projeto. O certificado sai
   sozinho, desde que o DNS já resolva.
3. Clone o repositório em `/root/enem-project` e crie o `deploy/.env` a partir
   do `deploy/.env.example`, com `POSTGRES_PASSWORD` e `CORS_ORIGIN`.
4. Instale o script e rode. As migrações são aplicadas quando o backend sobe:
   ```bash
   install -m 755 /root/enem-project/deploy/deploy-enem.sh /usr/local/bin/deploy-enem
   deploy-enem
   ```
5. O banco sobe vazio. Copie o local já populado (~12 MB), a partir da sua
   máquina. O comando substitui as tabelas que existirem no destino:
   ```bash
   docker exec enem-postgres pg_dump -U enem -d enem --clean --if-exists --no-owner --no-privileges \
     | ssh vps 'docker exec -i enem-postgres psql -U enem -d enem'
   ```

## GitHub Actions

| Nome | Tipo | Valor |
| --- | --- | --- |
| `VPS_SSH_KEY` | Secret | Chave privada restrita ao `deploy-enem` |
| `VPS_HOST` | Secret | IP ou domínio da VPS |
| `HEALTHCHECK_URL` | Variable | URL do backend que responde 200, como `/exams/years` |

No `authorized_keys` da VPS, a chave fica presa a `command="/usr/local/bin/deploy-enem"`.
Ela não abre shell: mesmo vazada, só dispara o deploy.

## Vercel

1. Importe o repositório com **Root Directory** = `frontend`. O Vite é detectado.
2. Defina `VITE_API_URL` com o domínio do backend.

O `vercel.json` já cuida do fallback da SPA.
