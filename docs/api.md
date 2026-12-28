# Endpoints

Em produção, a base é `https://apienem.rafaelrangelalmeida.com`.

| Método | Rota                       | Descrição                                       | Limite   |
| ------ | -------------------------- | ----------------------------------------------- | -------- |
| GET    | `/exams/years`             | Anos disponíveis (mais recente primeiro)        | 60/min   |
| GET    | `/exams/:year/disciplines` | Disciplinas + idiomas do ano                    | 60/min   |
| POST   | `/exams/draw`              | Sorteia as questões de uma ou mais seleções     | 20/min   |
| POST   | `/exams/check`             | Corrige respostas (o gabarito fica no servidor) | 150/min  |
| POST   | `/pdf/questions`           | Gera o PDF das questões sorteadas               | 5/min    |

O limite é por IP e por rota, contado numa janela deslizante de um minuto
(`@nestjs/throttler`). Estourar devolve `429` com um header `Retry-After`. Em
produção quem fala com o backend é o Caddy, então o app roda com `trust proxy`
pra contar o IP real que ele encaminha — sem isso todo mundo dividiria a mesma
cota. O `/pdf/questions` é o mais apertado porque cada PDF baixa as imagens de
todas as questões e monta o documento inteiro. Já o `/exams/check` é folgado de
propósito: no modo treino o front corrige uma questão por vez, então um simulado
de 45 questões são 45 chamadas — mais ainda se o aluno trocar de resposta.

```jsonc
// POST /exams/draw  →  ExamQuestion[]  (sem as respostas)
{
  "selections": [
    { "year": 2023, "discipline": "matematica", "amount": 5 },
    { "year": 2016, "discipline": "linguagens", "amount": 5 }
  ]
}

// POST /exams/check  →  [{ year, index, correct, correctAlternative }]
// `letter: null` = em branco, conta como erro.
{ "answers": [{ "year": 2023, "index": 147, "letter": "B" }] }

// POST /pdf/questions  →  application/pdf
// As questões vão por referência: o servidor as relê do banco, então o
// gabarito nunca precisa passar pelo navegador.
{
  "refs": [
    { "year": 2023, "index": 147 },
    { "year": 2016, "index": 100 }
  ]
}
```
