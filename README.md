<h1 align="center">ENEM Simples</h1>

<p align="center">
  Simulados com 15 anos de prova, sem cadastro.
</p>

<p align="center">
  <strong>Português</strong> · <a href="README.en.md">English</a> · <a href="https://enem.rafaelrangelalmeida.com">Abrir o site</a> · <a href="docs/api.md">Endpoints</a> · <a href="docs/notas-tecnicas.md">Notas técnicas</a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

![Montagem de um simulado no ENEM Simples](docs/home.png)

Você escolhe as matérias, os anos e quantas questões quer de cada. Depois responde no site ou baixa um PDF com gabarito.

As questões vêm da [api.enem.dev](https://api.enem.dev), de 2009 a 2023.

## O que dá pra fazer

- Misturar matérias e anos no mesmo simulado.
- Responder no modo **treino**, que corrige a cada questão, ou **prova**, que só corrige no fim.
- Ver o acerto por matéria e revisar as respostas.
- Baixar o simulado em PDF de duas colunas, com gabarito no final.
- Fechar a aba e continuar depois, no mesmo navegador.

<p align="center">
  <img width="36%" alt="Montagem do simulado no celular" src="docs/home-mobile.png">
  &nbsp;&nbsp;
  <img width="36%" alt="Questão com figura no celular" src="docs/question-mobile.png">
</p>

## Arquitetura

```mermaid
flowchart LR
    U["Navegador"] -->|páginas| V["React na Vercel"]
    U -->|HTTPS| C["Caddy"]
    C --> A["API · NestJS"]
    A --> DB[("PostgreSQL")]
    E["api.enem.dev"] -.->|coleta, uma vez| DB
    E -->|figuras| U
    E -->|figuras do PDF| A
```

A API e o banco rodam em Docker Compose numa VPS. Só o Caddy recebe tráfego de fora.

## Decisões que podiam ter sido outras

<details>
<summary><strong>As provas ficam num banco próprio</strong></summary>
<br>

A api.enem.dev aceita 10 requisições a cada 10 segundos, e um simulado com várias matérias e anos passa disso sozinho. Por isso as questões são coletadas uma vez e lidas do PostgreSQL.

</details>

<details>
<summary><strong>Sem plano B, de propósito</strong></summary>
<br>

Se o PostgreSQL cai, a API falha. Voltar para a origem trocaria uma queda clara por uma lentidão intermitente.

</details>

<details>
<summary><strong>O rótulo da origem erra</strong></summary>
<br>

Em 149 das 2.749 questões, a matéria informada não bate com a posição no caderno. O sorteio usa o bloco da prova, deduzido por maioria, e nunca o rótulo da questão.

</details>

<details>
<summary><strong>O gabarito fica no servidor</strong></summary>
<br>

As questões chegam ao navegador sem a resposta, e a correção é feita pela API. Isso evita ver a resposta sem querer, mas não impede quem quiser trapacear.

</details>

<details>
<summary><strong>Percentual de acerto, não nota TRI</strong></summary>
<br>

A nota real do ENEM depende de parâmetros de cada questão que a origem não fornece. Uma estimativa seria um número inventado, então o resultado mostra só o percentual.

</details>

## Como rodar

Você precisa de Node 24, pnpm e Docker.

```bash
git clone https://github.com/Rafael19722/enem-project.git
cd enem-project
docker compose up -d
```

Popule o banco e suba a API. A coleta respeita o limite da origem e leva alguns minutos, só na primeira vez:

```bash
cd backend
cp .env.example .env
pnpm install
pnpm run db:ingest
pnpm run start:dev
```

Em outro terminal, a partir da raiz, suba o site:

```bash
cd frontend
cp .env.example .env
pnpm install
pnpm run dev
```

O site abre em http://localhost:5173 e a API em http://localhost:5000. Os `.env.example` já vêm prontos para uso local.

## Deploy

O GitHub Actions roda o lint, o build e a imagem Docker em cada PR. Quando o CI passa na `main`, o deploy na VPS sai sozinho. O passo a passo está em [`deploy/README.md`](deploy/README.md).

## O que isso não resolve

- Questões de inglês são corrigidas pelo gabarito da questão de espanhol de mesmo número. No PDF, a de espanhol sai no lugar. [Entenda o motivo](docs/notas-tecnicas.md#limitação-conhecida).
- Só um simulado fica salvo por vez. Não há histórico nem cronômetro.
- Sete questões vêm da origem sem a alternativa E.
- O projeto ainda não tem testes automatizados.

## Autor

**Rafael Rangel** · [Portfólio](https://portifolio.rafaelrangelalmeida.com/#enem) · [LinkedIn](https://www.linkedin.com/in/rafael-rangel1/) · [GitHub](https://github.com/Rafael19722)
