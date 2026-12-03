# Validação de Atividades — A3 Estacionamento Rotativo Central

**Data:** 2026-12-03
**Repositório:** `/home/diogo/orca/projects/A3 Banco de Dados`
**Commit de código avaliado:** `ae8d695` (a tag `v1.0.0` é recriada no commit final, que inclui este relatório)
**Modo:** estático + Docker (volume novo; Docker Desktop na porta 5433 e daemon nativo em projeto isolado na porta 5434)

## Resumo executivo

| Seção | Itens verificados | Defeitos críticos | Defeitos médios | Defeitos baixos | Status |
|---|---:|---:|---:|---:|---|
| Funciona (arquivos existem e rodam) | 21 | 0 | 0 | 0 | ✅ |
| Faz sentido com o trabalho (regras de negócio) | 15 | 0 | 0 | 0 | ✅ |
| Markdown bate com o código | 15 | 0 | 0 | 1 | ✅ com ressalva |

**Conclusão curta:** o projeto está pronto para a entrega técnica. Não há defeito crítico ou médio. A única ressalva baixa é que os resultados de Q02, Q05 e Q09 no README são um retrato da subida de 24/11/2026; uma subida nova em outra data devolve números diferentes porque o seed usa `CURRENT_DATE`/`CURRENT_TIMESTAMP` — o próprio README avisa disso.

---

## 1. Funciona? (código/query/teste executa?)

### Arquivos e artefatos esperados

| Arquivo / artefato | Esperado? | Encontrado? | Evidência |
|---|---|---|---|
| `der/estacionamento.puml` | sim | sim | 7 entidades; `der/estacionamento.png` também existe |
| `postgresql/01_ddl.sql` | sim | sim | 7 tabelas, 7 `pk_`, 5 `uk_`, 8 `fk_`, 15 `ck_`, 8 FKs `ON DELETE RESTRICT`, 0 constraints fora do padrão |
| `postgresql/02_inserts.sql` | sim | sim | 2 tipos, 120 vagas, 31 veículos, 2 tarifas, 31 permanências, 15 pagamentos |
| `postgresql/03_consultas.sql` | sim | sim | 10 marcadores `-- @Q01`…`-- @Q10`; execução real com `PSQL_EXIT=0` |
| `postgresql/04_indices.sql` | sim | sim | 3 `CREATE INDEX` em `permanencia` |
| `procedures/postgresql_procedures.sql` | sim | sim | 2 procedures, 2 funções de trigger, 2 triggers; 0 `COMMIT`/`ROLLBACK` |
| `docker/postgres-init.sh` | sim | sim | `set -euo pipefail` + `ON_ERROR_STOP=1`; ordem DDL → seed → procedures → índices |
| `docker-compose.yml` | sim | sim | Serviços `postgres`, `testes` e `app`; `DB_URL` interno em `postgres:5432` |
| `docker/Dockerfile.app` | sim | sim | Build Maven + runtime JRE 21 |
| `docker/Dockerfile.testes` | sim | sim | Maven 3.9 + Temurin 21 |
| `app/pom.xml` | sim | sim | `maven.compiler.release=21`, driver PostgreSQL, JUnit 5, fat JAR |
| `app/src/main/java/.../App.java` | sim | sim | `autoCommit=false`, `PreparedStatement`, `CallableStatement`, `escapeSyntaxCallMode=callIfNoReturn`, `Savepoint`, `BigDecimal`; nenhum SQL concatenado com valor |
| `app/src/test/java/` | sim | sim | 25 métodos `@Test` em 5 classes; rollback em todas |
| `performance/medir.sql` | sim | sim | 157 linhas; cria o esquema isolado `medicao` |
| `performance/explain_antes_depois.txt` | sim | sim | 225 linhas e 6 `Execution Time` reais |
| `README.md`, `AGENTS.md`, `config.md`, `.gitignore` | sim | sim | Presentes; `.gitignore` cobre `target/`, `.venv/`, `.env`, `*.zip` |

### Validação dinâmica

**Subida limpa** (`PG_PORT=5433 docker compose down -v` + `up -d --wait`): volume novo criado, container `healthy` e init completo:

```text
[init] executando /scripts/postgresql/01_ddl.sql
[init] executando /scripts/postgresql/02_inserts.sql
[init] executando /scripts/procedures/postgresql_procedures.sql
[init] executando /scripts/postgresql/04_indices.sql
[init] concluído.
```

**Catálogo do banco:**

| Item | Resultado real |
|---|---|
| Tabelas | 7 (`tipo_veiculo`, `vaga`, `veiculo`, `tarifa`, `permanencia`, `pagamento`, `auditoria_permanencia`) |
| Constraints | 7 `pk_`, 5 `uk_`, 8 `fk_`, 15 `ck_`; 8/8 FKs com `confdeltype='r'`; 0 sem prefixo |
| Dados | 2 tipos, 120 vagas, 31 veículos, 2 tarifas, 31 permanências (14 `ABERTA` / 17 `FECHADA`), 15 pagamentos, 0 auditorias |
| Índices em `permanencia` | `pk_permanencia`, `uk_permanencia_veiculo_aberta`, `idx_permanencia_status_entrada`, `idx_permanencia_vaga_entrada`, `idx_permanencia_veiculo` |
| Procedures | `registrar_entrada`, `registrar_saida` |
| Triggers | `trg_permanencia_valida`, `trg_permanencia_auditoria` |

**Consultas:** `psql -f /scripts/postgresql/03_consultas.sql` → `PSQL_EXIT=0`, com 10 resultados. Nesta subida (03/12/2026):

| Consulta | Resultado real |
|---|---|
| Q01 | CARRO 100/10/90/10,00%; MOTO 20/4/16/20,00% |
| Q02 | 6 dias: 21/11 R$ 115,00 (115,00); 28/11 25,00 (140,00); 29/11 36,00 (176,00); 30/11 47,00 (223,00); 01/12 20,00 (243,00); 02/12 104,00 (347,00) |
| Q03 | 11 linhas, com empate nas posições 7 e 10 |
| Q04 | CARRO média 108,34 / mín. 15,00 / máx. 300,02; MOTO média 84,38 / mín. 15,00 / máx. 300,00 |
| Q05 | 12 horas com movimento (6–17); somas 31 entradas e 17 saídas |
| Q06 | CARTAO 101,00 (29,11%); DINHEIRO 110,00 (31,70%); PIX 136,00 (39,19%) |
| Q07 | 89 vagas (`C020`–`C100` e `M013`–`M020`) |
| Q08 | COBRADO 13 / 247,00; TICKET_PERDIDO 2 / 100,00; TOLERANCIA 2 / 0,00 |
| Q09 | 2026-11: 223,00; 2026-12: 124,00, anterior 223,00, variação −44,39% |
| Q10 | 6 células + 2 subtotais + total 347,00, em 9 linhas |

**Conferência do seed:**

- 17 permanências fechadas recalculadas pela tarifa: **0 divergências** de valor.
- 15 pagamentos comparados com valor e saída da permanência: **0 divergências**.
- `13 + 2 + 2 = 17` permanências fechadas conferem com Q08.

**Suíte JUnit:** `PG_PORT=5433 docker compose run --rm testes` →

```text
Tests run: 25, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Distribuição real: `ProcedureTest` 7, `ConsultasQ01aQ10Test` 10, `DdlConstraintTest` 4, `TriggerTest` 3, `ConcorrenciaTest` 1.

**Aplicação:** `PG_PORT=5433 docker compose --profile apps run --rm app` executou o roteiro completo: CARRO 90 / MOTO 16 vagas livres, entrada `APP1A01` na vaga `C001`, saída da permanência de 10h (R$ 45,00, PIX), `ESTAC-002` na saída repetida, `ESTAC-004` no tipo incompatível e `[TX] ROLLBACK efetuado (padrão)`.

### Defeitos

Nenhum defeito crítico, médio ou baixo nesta seção.

---

## 2. Faz sentido com o trabalho? (regras de negócio)

| Regra | Onde está no código | Status | Evidência |
|---|---|---|---|
| RN-01 | `registrar_entrada` | ✅ | Escolhe vaga `ativa` do mesmo tipo, sem permanência aberta, com `FOR UPDATE SKIP LOCKED`; sem vaga → `ESTAC-001` |
| RN-02 | `registrar_saida` + `tarifa.tolerancia_min` | ✅ | `v_minutos <= tolerancia_min` → 0; seed/testes cobrem 15:00 e 15:01 |
| RN-03 | `tarifa` + `registrar_saida` | ✅ | CARRO: 12,00 / fração 30 min / 4,00 / teto 45,00; cálculo com `CEIL` e `LEAST` |
| RN-04 | `tarifa` + `registrar_saida` | ✅ | MOTO: 8,00 / fração 30 min / 3,00 / teto 30,00 |
| RN-05 | `registrar_saida` + `ticket_perdido` | ✅ | Ticket perdido sobrepõe o tempo: CARRO 60,00 / MOTO 40,00; seed C009 e M008 |
| RN-06 | `registrar_entrada` + `trg_permanencia_valida` | ✅ | Vaga ativa e do mesmo tipo na entrada; trigger reforça tipo com `ESTAC-004` |
| RN-07 | Índice único parcial + `trg_permanencia_valida` | ✅ | `uk_permanencia_veiculo_aberta` + `ESTAC-005` (sobreposição) + `ESTAC-006` (segunda aberta); teste de concorrência com 2 conexões |
| RN-08 | `registrar_saida` + constraints | ✅ | Só fecha permanência `ABERTA` (`ESTAC-002`); valor 0 não gera pagamento; pagamento > 0 é inserido antes de fechar; `ck_permanencia_status_saida` garante a consistência |
| RN-09 | `pagamento` + `registrar_saida` | ✅ | `ck_pagamento_forma` limita a `DINHEIRO/PIX/CARTAO`; `ck_pagamento_valor > 0`; UK por permanência; valor 0 não insere linha |
| RN-10 | `registrar_saida` | ✅ | Cálculo por duração total, sem restrição de horário; teto aplicado por permanência |

Conferências transversais:

| Verificação | Status | Evidência |
|---|---|---|
| Sem sintaxe Oracle (`VARCHAR2`, `NUMBER`, `SERIAL`, `SYSDATE`, `DUAL`, `NVL`, `ROWNUM`) | ✅ | Busca recursiva em SQL/procedures/app/docker sem ocorrências |
| Procedures sem `COMMIT`/`ROLLBACK` | ✅ | 0 ocorrências no arquivo de procedures |
| Todas as FKs com `ON DELETE RESTRICT` | ✅ | 8 FKs no catálogo, 8 com `confdeltype='r'` |
| Constraints nomeadas | ✅ | 0 constraints `pk/uk/fk/ck` fora do padrão |
| Sem segredo real, `.env` ou dado pessoal | ✅ | Nenhum `.env`; apenas a senha de laboratório documentada; dados fictícios |

### Defeitos

Nenhum defeito encontrado.

---

## 3. Markdown bate com o código?

| Afirmação do README | Onde está no código | Bate? | Diferença / observação |
|---|---|---|---|
| 7 tabelas | `01_ddl.sql` | ✅ | 7 `CREATE TABLE` |
| 7 `pk_`, 5 `uk_`, 8 `fk_`, 15 `ck_` | `01_ddl.sql` / catálogo | ✅ | Contagem real idêntica; 0 fora do padrão |
| 8 FKs com `ON DELETE RESTRICT` | `01_ddl.sql` / catálogo | ✅ | 8/8 com `confdeltype='r'` |
| 120 vagas, 31 veículos, 31 permanências (14/17), 15 pagamentos | banco criado do zero | ✅ | Contagens reais idênticas |
| 10 consultas Q01–Q10 com 2+ JOIN, 2+ window, 2+ agregação, 1 anti-join e 1 ROLLUP | `03_consultas.sql` | ✅ | 10 marcadores; 6 consultas com JOIN; 4 `OVER`; `NOT EXISTS` em Q07; `GROUP BY ROLLUP` em Q10 |
| 3 índices de performance | `04_indices.sql` / catálogo | ✅ | 3 `idx_permanencia_*` (além da PK e do índice único parcial da RN-07) |
| 2 procedures + 2 triggers | `procedures/postgresql_procedures.sql` | ✅ | 2 procedures e 2 triggers no catálogo (o `decisions.md` pede 2 triggers) |
| 25 testes JUnit | `app/src/test/java` / suíte | ✅ | 25 `@Test`; `Tests run: 25, Failures: 0, Errors: 0, Skipped: 0` |
| Q01 = 10/100 e 4/20 | execução real | ✅ | Idêntico |
| Q03 = 11 linhas com empate | execução real | ✅ | 11 linhas; posições 7 e 10 empatadas |
| Q07 = 89 vagas | execução real | ✅ | 89 linhas, incluindo `C100` e `M020` |
| Q06/Q10 = 347,00 | execução real | ✅ | Q06 total 101+110+136 = 347; Q10 total geral 347 |
| Q08 = 13/2/2 | execução real | ✅ | 13 COBRADO, 2 TICKET_PERDIDO, 2 TOLERANCIA |
| Q02, Q05 e Q09 | execução real | ⚠️ | Valores do README são da subida de 24/11/2026 (5 dias/232,00; 16 horas; 115,00→232,00). Nesta subida de 03/12/2026: 6 dias/347,00; 12 horas; 223,00→124,00 (−44,39%). O README avisa que as datas são relativas e que Q02/Q09 dependem da subida |
| "14 testes" em B3/B4/C1/C2 | histórico do README | ✅ | São retratos das etapas (10 consultas + 4 DDL); o total final de 25 está no Estado atual e na C4 |
| D1/D2 concluídas; D3 com zip/capa pendente; D4 cancelada | `atividades.md` / README | ✅ | Coerente com os checkboxes; a tag `v1.0.0` fica no commit final da `frenteD/entrega` |

### Detalhe da ressalva baixa

- **[Baixa] Reprodutibilidade de Q02, Q05 e Q09.** O README identifica corretamente que os resultados são de 24/11/2026 e que as datas do seed são relativas. Ainda assim, a tabela “Resultados reais” pode ser lida como valores atuais: em uma subida nova, Q02, Q05 e Q09 mudam. Sugestão opcional: rotular a tabela como “retrato da subida de 24/11/2026” e manter a nota de que os testes JUnit de Q02/Q09 calculam a expectativa a partir de `pagamento`. Não é erro de código nem de regra de negócio.

---

## Tarefas de `atividades.md` não concluídas

Todas as tarefas das Frentes 0, A, B e C estão `[x]` e com `- **Dono:**` preenchido (26 de 27 tarefas concluídas). Restam:

| Tarefa | Status no checkbox | Dono | Bloqueia? |
|---|---|---|---|
| D3. Zip com `.git` e capa PDF | `[ ]` no segundo item (o primeiro, tag/commits, está `[x]`) | Diogo Fernandes | sim, para o pacote final |
| D4. Apresentação | `[ ]` | Diogo Fernandes | não — cancelada pelo grupo |

Observação: a tag `v1.0.0` é recriada no commit final da `frenteD/entrega`, que inclui este relatório; o código avaliado é `ae8d695`. Ela é local e não foi enviada ao remoto, conforme a regra do `AGENTS.md`.

---

## Conclusão e próximos passos

**Pronto e validado:**

- DDL, seed, 10 consultas, 3 índices, 2 procedures, 2 triggers, app Java e suíte de 25 testes.
- Cópia limpa refeita do zero: init completo, catálogo correto, `PSQL_EXIT=0`, `Tests run: 25, Failures: 0, Errors: 0, Skipped: 0` e demo do app com ROLLBACK.
- Regras RN-01 a RN-10 conferidas no código e nos dados.
- Nenhum defeito crítico ou médio.

**Antes de entregar:**

1. Montar o zip com `.git` (sem `target/`, `.venv/` ou dados locais) e a capa PDF com nomes/RAs/link/tag/hash.
2. Conferir que a tag `v1.0.0` e o zip apontam para o mesmo commit final (o código avaliado é `ae8d695`; o commit final inclui este relatório).
3. Opcional: deixar explícito no README que a tabela de Q02/Q05/Q09 é o retrato de 24/11/2026.

**Comandos usados na validação:**

```bash
PG_PORT=5433 docker compose down -v
PG_PORT=5433 docker compose up -d --wait
PG_PORT=5433 docker compose run --rm testes
PG_PORT=5433 docker compose --profile apps run --rm app
PG_PORT=5433 docker compose exec -T postgres psql -X -v ON_ERROR_STOP=1 \
  -U estacionamento -d estacionamento -f /scripts/postgresql/03_consultas.sql
```
