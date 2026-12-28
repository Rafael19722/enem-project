# Notas técnicas

O código do backend quase não tem comentários: o que explicaria o porquê das
coisas está aqui. Leia antes de mexer em parsing, layout do PDF, coleta ou
dedução de blocos.

- [Coleta](#coleta)
- [Banco de dados](#banco-de-dados)
- [Peculiaridades da api.enem.dev](#peculiaridades-da-apienemdev)
- [Conteúdo, imagens e PDF](#conteúdo-imagens-e-pdf)
- [Limitação conhecida](#limitação-conhecida)

**O design do simulado online** está em [`specs/simulado-online.md`](../specs/simulado-online.md), incluindo o
que ele deliberadamente não promete (nota TRI, proteção contra trapaça).

## Coleta

`pnpm run db:ingest` aplica as migrações, coleta a API e grava os 15 anos. Anda
a ~1 requisição por segundo de propósito e leva alguns minutos.

O que vem da API é guardado cru em `backend/data/enem/<ano>.json` **antes** de
virar linha: mexer no schema e recarregar não custa requisição nenhuma, e uma
coleta interrompida retoma de onde parou.

```bash
pnpm run db:ingest -- 2023 2022   # só esses anos
pnpm run db:ingest -- --refetch   # ignora o cache e busca de novo
```

## Banco de dados

O schema comentado está em `backend/prisma/schema.prisma`, e as migrações em
`backend/prisma/migrations/`. `pnpm run db:migrate` aplica as migrações sem
popular nada.

| Modelo | Tabela | O que guarda |
| --- | --- | --- |
| `Exam` | `exams` | Um ano, com as listas de disciplinas e idiomas como a API entrega |
| `DisciplineBlock` | `discipline_blocks` | Onde cada matéria começa e termina no caderno daquele ano |
| `Question` | `questions` | A questão crua: enunciado em markdown, gabarito, disciplina |
| `Alternative` | `alternatives` | As alternativas, uma linha por letra |
| `QuestionFile` | `question_files` | As figuras do enunciado, na ordem em que a API as lista |

Duas coisas que o Prisma não modela vivem escritas à mão na migração inicial: o
índice único **parcial** em `(year, index) WHERE language IS NULL` e o `CHECK`
de `discipline_blocks`. Um `prisma migrate dev` futuro vai querer removê-los —
recuse, ou reescreva a migração gerada.

**A chave de uma questão é `(year, index, language)`, não `(year, index)`.** As
cinco vagas de língua estrangeira existem uma vez por idioma — o ENEM 2023 tem
duas "Questão 1", uma de espanhol e outra de inglês. E `index` tem furos:
questão anulada some (2023 não tem 34 nem 174).

**Os tipos do runtime vêm do Prisma.** `backend/src/common/question.ts` deriva
`Question` de `Prisma.QuestionGetPayload`, então não há interface escrita à mão
espelhando as colunas nem mapeamento de linha pra objeto. A forma que a
`api.enem.dev` devolve é outra coisa e vive só na ingestão, como `ApiQuestion`
em `backend/src/database/enem-source.ts`.

**O enunciado é guardado como veio, em markdown.** A limpeza continua em
`backend/src/common/question-content.ts`, rodando na leitura. Guardar o texto já
parseado congelaria no banco os bugs do parser do dia da ingestão — e cada
correção dele exigiria repopular tudo.

**`discipline_blocks` existe porque `questions.discipline` não é confiável.** O
rótulo por questão da API tem erro; o bloco é deduzido por maioria a partir da
posição no caderno. O sorteio filtra por `block_discipline`, nunca por
`discipline`. A dedução vive em `backend/src/database/discipline-blocks.ts`,
rodando só na ingestão.

## Peculiaridades da api.enem.dev

**O layout do ENEM muda conforme o ano.** A prova sempre tem quatro blocos de 45
questões, mas a ordem das matérias não é fixa: 2017 trocou Linguagens e Ciências
Humanas de lugar, e 2009 ordena as ciências de outro jeito. Por isso o bloco de
cada disciplina é deduzido do manifesto que a própria API devolve em
`/exams/{year}`, e por maioria — os rótulos de disciplina que ela dá questão a
questão contêm erros — divergem do bloco em 149 das 2.749 questões. A dedução
está em `backend/src/database/discipline-blocks.ts` e roda uma vez, na ingestão:
o runtime só lê a coluna `block_discipline`.

**A paginação da API não é a que se espera.** Em `/exams/{year}/questions`,
`offset` é o *número da questão* (1-based), não um cursor de registros, e
`limit` conta registros devolvidos — então uma página pode terminar além de
`offset + limit` e às vezes devolve um registro a mais que o pedido. A coleta
por isso continua a partir do maior índice que realmente viu, em vez de somar
`limit` ao offset.

**Sem `?language=`, a API escolhe espanhol** para as cinco vagas de língua
estrangeira, em vez de devolver os dois idiomas. Cada idioma listado no ano
precisa de uma passada própria — 2009 não lista nenhum e 2011 só espanhol.

**2011 não tem pool de idioma.** A API lista espanhol para o ano, mas devolve as
cinco vagas de língua estrangeira como registros duplicados e sem `language` —
duas cópias idênticas da mesma questão em inglês. Não há o que sortear em
`ingles` ou `espanhol` nesse ano, e as cinco caem dentro de `linguagens`.

**Sete questões vêm com quatro alternativas**, sem a letra E (2011 q180, 2013
q64, 2016 q47, 2021 q105 e q175, 2022 q144 e q166). É falha do dado de origem,
não da coleta: quem renderiza não pode assumir cinco.

## Conteúdo, imagens e PDF

**O conteúdo é parseado uma vez só, no servidor**
(`backend/src/common/question-content.ts`). O PDF e a web consomem os mesmos
segmentos de texto e figura, então as peculiaridades da API são tratadas num
lugar só:

- figura embutida no meio da frase, que precisa sair em ordem de leitura e não
  empilhada no fim (2023 q152 vira "Considere 0,3 como aproximação para ." sem
  isso), com a pontuação órfã colada de volta na frase anterior;
- `_N_` e `_I_`, que a API emite como itálico de markdown e sem tratamento são
  lidos literalmente;
- headers "TEXTO" que o OCR escreve com homóglifos cirílicos;
- quebras de parágrafo, que são conteúdo: enunciado, citação da fonte e pergunta
  viram um bloco ilegível se todo espaço em branco for colapsado. Espaço
  horizontal colapsa, sequência de `\n` vira uma quebra só.

**As imagens da API não têm escala padronizada** (variam de 35px a 1248px de
largura). Figuras e fórmulas de alternativa são normalizadas por regras
diferentes: figura de enunciado cabe na largura da coluna, fórmula de
alternativa é escalada pela altura da linha de texto. E a maioria é PNG com
transparência e traço escuro: na web elas vão sobre uma placa branca, senão
somem no modo noturno.

**As fontes são versionadas junto** (`backend/src/pdf/fonts/`). O Helvetica
embutido no pdfkit só cobre Latin-1 e corrompe `π`, `−`, `≠`, `∈` e `µ`, que
aparecem nas provas. O `nest-cli.json` copia os `.ttf` para o `dist` no build.

## Limitação conhecida

**Uma referência `(year, index)` é ambígua nas questões de idioma.** As cinco
vagas de língua estrangeira compartilham o índice, e `POST /exams/check` e
`POST /pdf/questions` mandam só ano e número — então uma questão de inglês é
resolvida pela de espanhol de mesmo número: a correção usa o gabarito errado, e
o PDF traz a questão de espanhol no lugar. É comportamento antigo, mantido na troca pro banco para não mexer no
contrato do cliente sem querer. Consertar é pôr `language` na referência, o que
mexe no frontend, na sessão do `localStorage` e nos dois DTOs.
