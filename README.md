# Post mortem INC-5208: A api que morre em todo deploy do compose

> Exercício de **Day 6** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| | |
|---|---|
| Resultado da revisão | Aprovado na revisão da plataforma |
| MTTR (medido pela plataforma) | 1 min 21 s |
| Formato | post mortem sem culpados, 8 seções |

## Resumo

Por seis noites seguidas (01/10 a 06/10), o deploy das 03:00 UTC da stack Giropops-Senhas (docker compose down + up -d) deixou a api em Exited (1) e o smoke test falhou; o plantão subia a api na mão. A causa foi uma corrida na subida: depends_on só esperava o container db ser criado, não o banco ficar pronto, e o db leva cerca de 6 s carregando 2,1 GB de AOF. Corrigido com healthcheck no db e depends_on com condition: service_healthy no compose.yaml.

## Impacto

Seis deploys seguidos (#413 a #418) falharam e a API do Giropops-Senhas ficou fora do ar a cada noite desde as 03:00 UTC até alguém subir a api na mão, entre 9 e 20 minutos depois (ex.: 03:09, 03:12, 03:20). Nesse período 100% das requisições falharam. Além da indisponibilidade, o plantão ficou preso em trabalho manual repetitivo e o SLO do pipeline de responder em até 15 s após o up nunca foi cumprido.

## Detecção

Detectado pelo smoke test do deploy.sh, que falhava ao chamar /health após o up, e pelo docker compose ps -a mostrando a api em Exited (1). Por seis noites o sinal foi tratado como incidente pontual e resolvido com subida manual, sem investigar o log da api. Só em 06/10 o ticket INC-5208 foi aberto com a decisão de corrigir a causa.

## Linha do tempo

- **15:35:58** — assumi o incidente
- **15:36:18** — `$ clear; cd /opt/giropops-stack; cat compose.yaml deploy.sh; tail -n 6 /var/log/incidente/*; docker compose ps -a; docker compose logs --tail 8 api` → Li o compose.yaml, o deploy.sh e o rastro: seis deploys falhos seguidos (#413 a #418), subidas manuais e sugestões de restart/sleep. O docker compose ps -a mostrou api Exited (1) e o log da api: 'Connection refused' em db:6379 e 'a conexão com o banco é aberta uma única vez na subida'.
- **15:36:26** — `$ clear; cat compose.yaml; cat deploy.sh; docker compose logs --tail 6 db; docker exec giropops-db-1 sh -c 'ls /app; cat /app/start.sh | head -30'` → Li o deploy.sh (down + up -d + smoke test em /health) e o log do db: ele carrega 2,1 GB de AOF por 6 s antes de abrir a porta 6379. Comparando com o log da api, ficou provada a corrida: a api tenta conectar no mesmo segundo em que o db começa a carregar.
- **15:36:32** — `$ clear; cat -A compose.yaml | head -40; docker exec giropops-db-1 sh -c 'cat /app/db-cli | head -15'` → Vi o compose.yaml completo: a api usa depends_on: [db] na forma curta e o db não tem healthcheck. O db-cli dentro da imagem do banco faz PING e só retorna PONG com a 6379 aceitando conexões, bom candidato para healthcheck.
- **15:36:44** — `$ clear; cp compose.yaml /tmp/compose.yaml.bak; sed -i 's|^ - db$| db:\n condition: service_healthy|' compose.yaml; sed -i '/image: giropops\/senhas-db:7.2/a\ healthcheck:\n test: ["CMD", "/app/db-cli", "ping"]\n interval: 1s\n timeout: 2s\n retries: 20\n s…` → Adicionei healthcheck no db (db-cli ping) e depends_on com condition: service_healthy na api, validei com docker compose config e rodei bash deploy.sh do zero: db Healthy em 6,7 s e a api subiu de primeira depois dele.
- **15:37:05** — `$ clear; docker compose ps -a; curl -s localhost:5000/health` → Conferi o resultado: api Up sem reinícios, db Up (healthy) e /health respondendo {status: ok, db: ok}, dentro do SLO de 15 s.
- **03:00** — Cenário: deploys #413 a #418 (01/10 a 06/10) às 03:00 UTC terminam com api Exited (1) e smoke test falho.
- **03:12** — Cenário: em cada noite o plantão sobe a api na mão minutos depois e ela funciona, porque o banco já terminou de carregar.
- **15:37:25** — conserto confirmado pelo servidor

## Causa raiz

No compose.yaml a api declarava depends_on: [db] na forma curta, que só garante a ordem de criação dos containers, não que o banco esteja aceitando conexões. O senhas-db 7.2 leva cerca de 6 s carregando o appendonly.aof (2,1 GB, 3,8 milhões de chaves) antes de abrir a porta 6379, e o db não tinha healthcheck para indicar quando estava pronto. A api 2.5 abre a conexão com o banco uma única vez na subida e encerra com código 1 se falhar; por isso, no deploy do zero, ela tentava conectar antes do banco estar pronto e morria com Connection refused. Subir na mão funcionava porque, minutos depois, o banco já estava pronto.

## Resolução

Editei /opt/giropops-stack/compose.yaml: no serviço db adicionei healthcheck com test ["CMD", "/app/db-cli", "ping"], interval 1s, timeout 2s, retries 20 e start_period 10s, usando o próprio cliente do banco, que só responde PONG quando a 6379 aceita conexões; na api troquei depends_on: [db] por depends_on: db: condition: service_healthy. Assim o Compose só cria a api quando o banco está pronto. Validei com docker compose config e rodei o deploy do zero com bash deploy.sh (down + up -d): db Healthy em 6,7 s, api Up de primeira sem reinício, curl /health respondendo {status: ok, db: ok} dentro do SLO de 15 s, e o servidor confirmou o conserto.

```yaml
services:
  db:
    image: giropops/senhas-db:7.2
    healthcheck:
      test: ["CMD", "/app/db-cli", "ping"]
      interval: 1s
      timeout: 2s
      retries: 20
      start_period: 10s
  api:
    depends_on:
      db:
        condition: service_healthy
```

## O que ajudou e o que atrapalhou

Ajudou: o log da api deixando explícito que a conexão com o banco é aberta uma única vez na subida e o log do db mostrando os 6 s de carga do AOF antes de aceitar conexões; comparar os horários dos dois logs provou a corrida. O db-cli ping já existente dentro da imagem serviu de healthcheck confiável. Atrapalhou: a subida manual mascarava a causa todas as noites, e as sugestões do canal (restart: always, sleep 10) tratavam o sintoma: reinício não contava como conserto e o sleep fixo quebraria quando o AOF crescesse.

## Ações para não repetir

1) Exigir healthcheck em todo serviço com estado e depends_on com condition: service_healthy entre dependências no Compose. 2) Fazer a api tentar reconectar ao banco com backoff em vez de sair na primeira falha (abrir item no backlog da api). 3) Tratar falha repetida de deploy como incidente com análise de causa já na segunda ocorrência. 4) Medir no pipeline o tempo até /health responder e alertar se passar de 15 s.
