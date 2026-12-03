# Estacionamento Rotativo Central

A3 — Projeto Integrador de Banco de Dados (2026/2).

Sistema de banco de dados para um estacionamento rotativo fictício com **100 vagas de carro e 20 de moto**. O problema: o controle manual gera saída sem cobrança, tarifa calculada errado, ticket perdido sem registro e nenhuma visão de ocupação/receita. O banco resolve isso com tarifa por tempo, tolerância, controle de lotação, pagamento e auditoria.

**Stack:** PostgreSQL 17, Java 21 (Maven/JDBC), JUnit 5 e Docker Compose.

## Como rodar

Pré-requisito: Docker com Compose (Docker Desktop no Windows/WSL). No WSL desta máquina, use `docker.exe`; se a porta 5432 estiver ocupada, prefixe com `WSLENV=PG_PORT PG_PORT=5433`.

```bash
docker compose down -v                # apaga o volume e força a reinicialização
docker compose up -d --wait           # sobe o PostgreSQL e roda o init
docker compose run --rm testes        # suíte JUnit (build + mvn test)
docker compose --profile apps run --rm app   # demo da aplicação Java (ROLLBACK padrão)
docker compose --profile apps run --rm app -- --efetivar  # demo com COMMIT
```

Conferir o banco:

```bash
docker compose exec postgres psql -U estacionamento -d estacionamento
```

Derrubar tudo:

```bash
docker compose down -v
```

### Credenciais de laboratório

- Banco: `estacionamento`
- Usuário: `estacionamento`
- Senha: `estacionamento_pwd`
- Porta: `${PG_PORT:-5432}` (use `PG_PORT=5433` se a 5432 estiver ocupada)

São credenciais de laboratório, não de produção.

## Regras de negócio

Regras fechadas no [`decisions.md`](decisions.md) §2 — este bloco é uma cópia para leitura; em caso de divergência, o `decisions.md` vence.

| ID | Regra |
|---|---|
| RN-01 | Entrada só com vaga ativa livre do tipo do veículo. |
| RN-02 | Permanência ≤ 15 min é gratuita; 15:01 já cobra. |
| RN-03 | Carro: 1ª hora R$ 12; cada fração iniciada de 30 min após a 1ª hora R$ 4; teto R$ 45. |
| RN-04 | Moto: 1ª hora R$ 8; fração R$ 3; teto R$ 30. |
| RN-05 | Ticket perdido: R$ 60 (carro) / R$ 40 (moto), sobrepondo a tarifa por tempo. |
| RN-06 | Veículo só ocupa vaga do mesmo tipo; vaga inativa não recebe. |
| RN-07 | No máximo 1 permanência aberta por veículo e nenhuma sobreposição de permanências na mesma vaga. |
| RN-08 | Saída só fecha com valor 0 ou com pagamento integral; permanência fechada não reabre e o valor não muda. |
| RN-09 | Formas de pagamento: `DINHEIRO`, `PIX`, `CARTAO`. Valor 0 não gera linha em `PAGAMENTO`. |
| RN-10 | Operação 24h; o teto é por permanência. |

Onde cada regra é imposta: RN-01, RN-06 e RN-07 pela procedure `registrar_entrada` e pelos triggers; RN-02 a RN-05, RN-08 e RN-09 pela `registrar_saida`; RN-10 pelo cálculo de tempo (Frentes C e B).

## Dados de exemplo

Seed em [`postgresql/02_inserts.sql`](postgresql/02_inserts.sql), executado pelo init logo após o DDL. Contagens impressas na subida limpa (`docker compose down -v && docker compose up -d --wait`, init sem erro):

| Tabela / recorte | Linhas |
|---|---:|
| `tipo_veiculo` | 2 |
| `tarifa` | 2 |
| `vaga` | 120 |
| `veiculo` | 31 |
| `permanencia` | 31 |
| `permanencia` ABERTA | 14 |
| `permanencia` FECHADA | 17 |
| `pagamento` | 15 |

Fronteiras cobradas (duração exata calculada no banco, valor gravado no seed):

| Duração | Carro | Moto |
|---|---:|---:|
| 15:00 | R$ 0,00 (tolerância) | R$ 0,00 (tolerância) |
| 15:01 | R$ 12,00 | R$ 8,00 |
| 60:00 | R$ 12,00 | R$ 8,00 |
| 60:01 | R$ 16,00 | R$ 11,00 |
| 90:00 | R$ 16,00 | R$ 11,00 |
| 90:01 | R$ 20,00 | R$ 14,00 |
| 5h00:00 | R$ 44,00 | R$ 30,00 (teto) |
| 5h00:01 | R$ 45,00 (teto) | — |
| ticket perdido (45:00) | R$ 60,00 | R$ 40,00 |


## DER e Decisões de Modelagem

![DER do Estacionamento Rotativo Central](der/estacionamento.png)

Arquivo-fonte: [`der/estacionamento.puml`](der/estacionamento.puml); imagem exportada em `der/estacionamento.png`. O DER usa as mesmas cardinalidades do DDL e do `decisions.md` §3.

### As 7 tabelas e seu papel

| Tabela | Papel no domínio | Chaves e regras estruturais |
|---|---|---|
| `tipo_veiculo` | Domínio fechado `CARRO` / `MOTO`. | PK `tipo_id`; UK `nome`; CHECK no nome. |
| `vaga` | Inventário de 100 vagas de carro e 20 de moto; não guarda ocupação. | PK `vaga_id`; UK `codigo` (`^[CM][0-9]{3}$`); FK `tipo_id`; `ativa`. |
| `veiculo` | Veículo anônimo, identificado apenas pela placa; criado na primeira entrada. | PK `veiculo_id`; UK `placa` (`^[A-Z]{3}[0-9][A-Z0-9][0-9]{2}$`); FK `tipo_id`. |
| `tarifa` | Regras de preço por vigência; insert-only (nova vigência = nova linha). | PK `tarifa_id`; UK `(tipo_id, vigencia_inicio)`; tolerância, 1ª hora, fração (minuto e valor), teto e ticket perdido. |
| `permanencia` | Entidade associativa **com estado** entre veículo e vaga; congela a tarifa da entrada. | PK `permanencia_id`; FKs `veiculo_id`, `vaga_id`, `tarifa_id`; `entrada`, `saida`, `valor`, `status`, `ticket_perdido`; CHECKs de data, valor e consistência `ABERTA`↔`saida NULL`; índice único parcial de uma aberta por veículo. |
| `pagamento` | Quitação integral da permanência; valor 0 não gera linha. | PK `pagamento_id`; FK + UK `permanencia_id` (0..1); `valor > 0`; `forma` em `DINHEIRO`/`PIX`/`CARTAO`; `data_hora`. |
| `auditoria_permanencia` | Log gravado por trigger (INSERT e mudanças de `status`/`valor`). | PK `auditoria_id`; FK `permanencia_id` (1..N); antes/depois, `usuario_bd`, `data_hora`; sem UK porque é histórico de eventos. |

Leitura da N:M: um veículo pode usar várias vagas ao longo do tempo e uma vaga pode receber vários veículos, mas a relação só existe como `permanencia`, com `entrada`, `saida`, `valor` e `status`. Ocupação atual é derivada das permanências `ABERTA` (Q01), não de um campo em `vaga`.

### Cardinalidades (mín., máx.)

| Relação | Card. | Leitura |
|---|---|---|
| `tipo_veiculo` → `vaga` | (1,1) — (0,N) | Um tipo tem 0..N vagas; toda vaga tem exatamente 1 tipo. |
| `tipo_veiculo` → `veiculo` | (1,1) — (0,N) | Um tipo tem 0..N veículos; todo veículo tem exatamente 1 tipo. |
| `tipo_veiculo` → `tarifa` | (1,1) — (1,N) | Um tipo tem 1..N tarifas (insert-only, uma por vigência); toda tarifa tem 1 tipo. |
| `veiculo` → `permanencia` | (1,1) — (0,N) | Um veículo tem 0..N permanências; toda permanência tem 1 veículo. |
| `vaga` → `permanencia` | (1,1) — (0,N) | Uma vaga tem 0..N permanências; toda permanência tem 1 vaga. |
| `tarifa` → `permanencia` | (1,1) — (0,N) | Uma tarifa congela 0..N permanências; toda permanência referencia 1 tarifa. |
| `permanencia` → `pagamento` | (1,1) — (0,1) | Uma permanência tem 0..1 pagamento (valor 0 não gera linha); todo pagamento tem 1 permanência. |
| `permanencia` → `auditoria_permanencia` | (1,1) — (1,N) | Toda permanência gera 1..N registros de auditoria; todo registro pertence a 1 permanência. |

`veiculo` ↔ `vaga` é **N:M** resolvida por `permanencia` — a associativa carrega `entrada`, `saida`, `valor` e `status` (entidade **com estado**).

### Decisões de modelagem

| Decisão | Por quê |
|---|---|
| **`PERMANENCIA` é entidade, não atributo** | Ela carrega estado próprio (`entrada`, `saida`, `valor`, `status`, `ticket_perdido`) e é a associativa **com estado** da N:M. Uma vaga pode ter muitas permanências no tempo e um veículo também; nenhum dos dois "guarda" a outra. |
| **Ocupação é derivada (sem status em `VAGA`)** | Status armazenado em `VAGA` fica desatualizado e permite duas fontes de verdade. A ocupação atual é `COUNT` de permanências `ABERTA` por vaga — Q01. |
| **Tarifa congelada por `tarifa_id`** | A permanência referencia a tarifa vigente na **entrada**. Como `tarifa` é insert-only (preço novo = linha nova), recalcular depois não muda o histórico. |
| **Todas as FKs `ON DELETE RESTRICT`** | Impede apagar tipo, vaga, veículo ou tarifa com dados dependentes. Nada de `CASCADE`: apagar histórico silenciosamente quebraria auditoria e receita. |
| **Sem entidade `CLIENTE`** | Escopo é rotativo avulso, sem mensalistas e sem reserva. Não há dado de pessoa a guardar; `veiculo` é anônimo, identificado só pela placa. |
| **Sem código de ticket** | O ticket não é entidade: `ticket_perdido` é um booleano em `PERMANENCIA` que dispara tarifa fixa (RN-05). |
| **`auditoria_permanencia` não tem `UK`** | É log de eventos: a mesma permanência pode gerar várias linhas (INSERT + updates de `status`/`valor`). |


## Estrutura

```text
.
├── README.md
├── AGENTS.md
├── config.md           # requisitos do computador para rodar o projeto
├── opencode.json
├── decisions.md          # fonte de verdade (congelado para agentes/IA)
├── atividades.md         # tarefas por frente
├── docker-compose.yml
├── der/                  # DER em PlantUML (Frente A)
├── postgresql/           # 01_ddl, 02_inserts, 03_consultas, 04_indices
├── procedures/           # procedures e triggers (Frente C)
├── performance/          # massa de dados e EXPLAIN antes/depois (Frente B)
├── app/                  # aplicação Java/Maven; testes DDL (A5) e consultas (B3)
└── docker/               # init do PostgreSQL e Dockerfiles
```

## Consultas Q01–Q10

Arquivo: [`postgresql/03_consultas.sql`](postgresql/03_consultas.sql), com um marcador `-- @Qnn` por consulta. Execução real: `docker compose exec -T postgres psql -X -v ON_ERROR_STOP=1 -U estacionamento -d estacionamento -f /scripts/postgresql/03_consultas.sql` → `PSQL_EXIT=0`, 10 consultas, sem erro. Técnicas exigidas presentes: 6 consultas com JOIN, 4 funções de janela (`SUM() OVER`, `RANK() OVER`, `SUM(SUM()) OVER ()`, `LAG() OVER`), agregações em todas, `NOT EXISTS` em Q07 e `GROUP BY ROLLUP` em Q10.

Resultados reais da subida com dados semeados em 24/11/2026 e consultas executadas em 25/11/2026 (datas relativas mudam com o dia da subida):

| Consulta | Resultado real |
|---|---|
| Q01 | CARRO: total 100, ocupadas 10, livres 90, 10,00%. MOTO: total 20, ocupadas 4, livres 16, 20,00%. |
| Q02 | 5 dias com pagamento: 19/11 R$ 25,00 (acum. 25,00); 20/11 R$ 36,00 (61,00); 21/11 R$ 47,00 (108,00); 22/11 R$ 20,00 (128,00); 23/11 R$ 104,00 (232,00). |
| Q03 | 11 linhas (empate na posição 10): 1 ABC9E01 60,00; 2 ABC8D90 45,00; 3 ABC7D89 44,00; 4 MOT8H90 40,00; 5 MOT7G89 30,00; 6 ABC6D78 20,00; 7 ABC4D56 16,00; 7 ABC5D67 16,00; 9 MOT6F78 14,00; 10 ABC2D34 12,00; 10 ABC3D45 12,00. |
| Q04 | CARRO: média 108,34 min, mínimo 15,00, máximo 300,02. MOTO: média 84,38 min, mínimo 15,00, máximo 300,00. |
| Q05 | 16 horas com movimento (6–22); soma de entradas = 31 (todas as permanências) e de saídas = 17 (fechadas). |
| Q06 | `CARTAO` R$ 101,00 (29,11%); `DINHEIRO` R$ 110,00 (31,70%); `PIX` R$ 136,00 (39,19%). Total R$ 347,00. |
| Q07 | 89 vagas nunca utilizadas: `C020`–`C100` (81 carros) e `M013`–`M020` (8 motos), incluindo as fronteiras `C100` e `M020`. |
| Q08 | `COBRADO` 13 / R$ 247,00; `TICKET_PERDIDO` 2 / R$ 100,00; `TOLERANCIA` 2 / R$ 0,00. |
| Q09 | 2026-10: R$ 115,00, anterior `NULL`, variação `NULL`. 2026-11: R$ 232,00, anterior R$ 115,00, variação 101,74%. |
| Q10 | CARRO: CARTAO 60,00 / DINHEIRO 88,00 / PIX 77,00 / subtotal 225,00. MOTO: CARTAO 41,00 / DINHEIRO 22,00 / PIX 59,00 / subtotal 122,00. Total geral 347,00. |

Conferência de consistência: as receitas de Q02 (232,00 no mês corrente), Q06 (347,00 no total) e Q10 (347,00) batem com a soma dos pagamentos; Q08 (13 + 2 + 2) cobre as 17 permanências fechadas.

### Testes JUnit das consultas

Arquivo: [`app/src/test/java/br/estacionamento/ConsultasQ01aQ10Test.java`](app/src/test/java/br/estacionamento/ConsultasQ01aQ10Test.java). Cada teste lê `postgresql/03_consultas.sql` do disco, isola o trecho entre `-- @Qnn` e o próximo marcador, executa só aquele `SELECT` e compara linhas/valores com os resultados derivados na B2. Para Q05 (horas das abertas dependem da subida) a asserção forte é a soma: 31 entradas e 17 saídas. Q02 e Q09 também dependem de `CURRENT_DATE`: em vez de valores fixos, o teste agrega a expectativa na hora a partir de `pagamento`, usando a mesma janela de 30 dias de Q02 e a mesma fórmula `LAG`/`ROUND(..., 2)` de Q09; assim a suíte passa em qualquer data de subida. Cada teste roda em transação com `rollback` no `@AfterEach`.

O serviço `testes` monta `./postgresql` em `/scripts/postgresql:ro` para o JUnit acessar o arquivo de consultas; fora do Docker o teste procura `postgresql/03_consultas.sql` ou `../postgresql/03_consultas.sql`, e aceita override por `SQL_CONSULTAS`.

Saída real: `docker compose run --rm testes` → `TESTES_EXIT=0`, `Tests run: 14, Failures: 0, Errors: 0, Skipped: 0` e `BUILD SUCCESS` (10 testes novos de consulta + 4 da A5).

Verificação de sensibilidade: cópia temporária do SQL com `WHERE va.ativa` trocado por `WHERE NOT va.ativa` (via `SQL_CONSULTAS`) → `Tests run: 14, Failures: 2, Errors: 0, Skipped: 0`, `BUILD FAILURE`, com falhas em `q01OcupacaoAtualPorTipo` e `q07VagasNuncaUtilizadas`. O arquivo original não foi modificado e a cópia foi removida.

### Índices de performance

Arquivo: [`postgresql/04_indices.sql`](postgresql/04_indices.sql), executado pelo init na ordem DDL → seed → procedures → índices. Três índices btree em `permanencia`, com `IF NOT EXISTS` para permitir reaplicação sem `DROP`. O índice único parcial `uk_permanencia_veiculo_aberta` (RN-07) continua vindo do `01_ddl.sql` e não é duplicado aqui.

| Índice | Colunas | Uso previsto |
|---|---|---|
| `idx_permanencia_veiculo` | `(veiculo_id)` | gasto por veículo e histórico (Q03) |
| `idx_permanencia_vaga_entrada` | `(vaga_id, entrada)` | ocupação/sobreposição por vaga (Q01, Q07) |
| `idx_permanencia_status_entrada` | `(status, entrada)` | abertas/fechadas e duração (Q04, Q05, Q08) |

Validação em banco criado do zero sem derrubar o volume compartilhado: projeto Compose separado `estacionamento-b4`, porta 5434 e volume próprio → `UP_EXIT=0`, log com `[init] executando /scripts/postgresql/04_indices.sql` e `[init] concluído.`; catálogo com exatamente 3 índices e `indexdef`:

```text
idx_permanencia_status_entrada | CREATE INDEX idx_permanencia_status_entrada ON public.permanencia USING btree (status, entrada)
idx_permanencia_vaga_entrada   | CREATE INDEX idx_permanencia_vaga_entrada ON public.permanencia USING btree (vaga_id, entrada)
idx_permanencia_veiculo        | CREATE INDEX idx_permanencia_veiculo ON public.permanencia USING btree (veiculo_id)
```

Suíte no mesmo banco limpo: `TESTES_EXIT=0`, `Tests run: 14, Failures: 0, Errors: 0, Skipped: 0`, `BUILD SUCCESS`. Os índices também foram aplicados no banco de laboratório compartilhado (`APLICAR_EXIT=0`, 3 `CREATE INDEX`, catálogo idêntico); o projeto temporário foi removido com `down -v` (`DOWN_EXIT=0`).

### Massa de dados e medição

Artefatos: [`performance/medir.sql`](performance/medir.sql) e [`performance/explain_antes_depois.txt`](performance/explain_antes_depois.txt). O script cria o esquema isolado `medicao` com as 7 tabelas do modelo (sem FKs/CHECKs, só para medição), copia 2 tipos/120 vagas/2 tarifas do `public` e gera **132.000 permanências** (120.000 `FECHADA` + 12.000 `ABERTA`) e **120.000 pagamentos**. Inserções usam `NOT EXISTS` e o script termina com `ANALYZE` para o planejador ter estatísticas reais.

Medição feita em projeto Compose separado (`estacionamento-b5`, porta 5434, volume próprio), sem criar/derrubar índice no `public`: `UP_EXIT=0`, `MEDIR_EXIT=0` (`132000 | 120000 | 120`); consultas Q01, Q07 e Q08 extraídas de `03_consultas.sql` por `@Qnn` e executadas com `SET search_path TO medicao, public;` e `EXPLAIN (ANALYZE, BUFFERS)`. Depois do plano "antes", os três índices foram criados **somente em `medicao`** e o plano "depois" foi capturado novamente; `public` continuou com 3 índices e 7 tabelas, e a suíte JUnit nesse banco deu `14` testes/`BUILD SUCCESS`. Projeto temporário removido (`DOWN_EXIT=0`).

| Consulta | Antes: acesso a `permanencia` / custo / buffers / tempo | Depois: acesso a `permanencia` / custo / buffers / tempo |
|---|---|---|
| Q01 | `Seq Scan` (filtro `ABERTA`, 12.000 linhas, 120.000 removidas) / `0.00..2884.00` / `hit=1234` / **17,561 ms** | `Bitmap Index Scan` em `idx_permanencia_status_entrada` + `Bitmap Heap Scan` (`Heap Blocks: exact=113`) / `138.24..1523.77` / `hit=113 read=12` / **10,329 ms** |
| Q07 | `Seq Scan` no `Nested Loop Anti Join` (estimativa 132.000 linhas, `loops=120`) / `0.14..3479.71` (anti-join) / `hit=255` / **1,356 ms** | `Index Only Scan` em `idx_permanencia_vaga_entrada` (`Index Cond: vaga_id = va.vaga_id`, `Heap Fetches: 0`) / `0.29..45.07` (anti-join) / `hit=124 read=118` / **1,345 ms** |
| Q08 | `Seq Scan` (filtro `FECHADA`, 120.000 linhas, 12.000 removidas) / `0.00..2884.00` / `hit=1234` / **74,748 ms** | `Seq Scan` (mesmo filtro) / `0.00..2884.00` / `hit=1234` / **70,467 ms** — sem mudança de plano |

Custo é a estimativa impressa pelo próprio `EXPLAIN`; buffers e tempos são da saída real. Os planos completos estão em [`performance/explain_antes_depois.txt`](performance/explain_antes_depois.txt).


## Uso de IA

**Resumo:** A IA foi usada como apoio na modelagem, estruturação, no SQL, nos testes, no app e na documentação. Todo artefato partiu do decisions.md/AGENTS.md, foi executado no PostgreSQL 17 + Docker e só foi aceito depois de conferido pelo grupo; decisions.md não foi editado por agente e nenhum tempo ou resultado foi inventado.

#### Estruturação e Modelagem

Para a estruturação inicial do projeto foi utilizado a skill grill-me (github.com/mattpocock/skills/tree/main/skills/productivity/grill-me), a skill auxiliou no fechamento de lacunas e demarcar o que deve ser feito e o que não deve ser feito.

Para isso criamos 3 arquivos que são a raiz do projeto:
- [`config.md`](config.md) — o que precisa estar instalado no computador para rodar o projeto (Docker, Git, portas, recursos).
- [`decisions.md`](decisions.md) — decisões fechadas; somente leitura para agentes/IA. O grupo só altera com justificativa registrada no commit e no log de IA.
- [`atividades.md`](atividades.md) — tarefas, dependências, definição de pronto e matriz da rubrica.

#### Execução

Os agentes de IA foram de suma importância para a agilidade do processo, tornando a criação de scripts, testes e documentação muito mais rápidos. Esses agentes sempre utilizavam como referência e delimitação do que devem ou não executar os arquivos apresentados anteriormente.

#### Validação

Para a validação do projeto como um todo, foi utilizado uma skill de autoria nossa usando como base o projeto que o professor Giovane deixou de exemplo e os requisitos da A3 do GoClass
