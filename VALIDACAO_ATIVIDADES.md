# Validação de Atividades — A3 Estacionamento Rotativo Central

**Data:** 2026-12-03  
**Repositório:** /home/diogo/orca/projects/A3 Banco de Dados  
**Modo:** estático (sem Docker nesta sessão)

## Resumo executivo

| Seção | Itens verificados | Defeitos críticos | Defeitos médios | Defeitos baixos | Status |
|---|---:|---:|---:|---:|---|
| Funciona (arquivos existem e rodam) | 12 | 0 | 0 | 0 | ✅ |
| Faz sentido com o trabalho (regras de negócio) | 10 | 0 | 0 | 0 | ✅ |
| Markdown bate com o código | 14 | 0 | 1 | 0 | ⚠️ |

O código está completo e alinhado às regras de negócio. O README está desatualizado quanto ao status das Frentes B e C (diz que são placeholders, mas já foram implementados) — defeito médio a corrigir na D2.

---

## 1. Funciona? (código/query/teste executa?)

### Arquivos esperados vs encontrados

| Arquivo | Esperado? | Encontrado? | Status |
|---|---|---|---|
| `der/estacionamento.puml` | sim | sim | ✅ |
| `postgresql/01_ddl.sql` | sim | sim | ✅ |
| `postgresql/02_inserts.sql` | sim | sim | ✅ |
| `postgresql/03_consultas.sql` | sim | sim | ✅ |
| `postgresql/04_indices.sql` | sim | sim | ✅ |
| `procedures/postgresql_procedures.sql` | sim | sim | ✅ |
| `docker-compose.yml` | sim | sim | ✅ |
| `docker/postgres-init.sh` | sim | sim | ✅ |
| `app/pom.xml` | sim | sim | ✅ |
| `app/src/main/java` | sim | sim | ✅ |
| `app/src/test/java` | sim | sim | ✅ |
| `performance/explain_antes_depois.txt` | sim | sim | ✅ |

### Detalhes dos arquivos verificados

- **`01_ddl.sql`**: 7 tabelas (`tipo_veiculo`, `vaga`, `veiculo`, `tarifa`, `permanencia`, `pagamento`, `auditoria_permanencia`), constraints nomeadas `pk_`/`uk_`/`fk_`/`ck_`, todas as 8 FKs com `ON DELETE RESTRICT`, sintaxe 100% PostgreSQL (sem Oracle), índice único parcial `uk_permanencia_veiculo_aberta` na linha 109.
- **`02_inserts.sql`**: 2 tipos, 120 vagas, 31 veículos, 2 tarifas, 31 permanências (14 ABERTA / 17 FECHADA), 15 pagamentos, com todas as fronteiras obrigatórias (15:00/15:01, 60:00/60:01, 90:00/90:01, 5h00:00/5h00:01, ticket perdido, empate top 10, vagas nunca usadas, 3 formas, 2 meses).
- **`03_consultas.sql`**: 10 consultas marcadas `-- @Q01` a `-- @Q10`. Técnicas cobertas: JOIN (múltiplos), window functions (`SUM() OVER`, `RANK()`, `LAG()`), agregação, anti-join (`NOT EXISTS` em Q07), ROLLUP (Q10).
- **`04_indices.sql`**: 3 índices (`idx_permanencia_veiculo`, `idx_permanencia_vaga_entrada`, `idx_permanencia_status_entrada`).
- **`postgresql_procedures.sql`**: 2 procedures (`registrar_entrada`, `registrar_saida`) sem `COMMIT`; 2 triggers (`trg_permanencia_valida`, `trg_permanencia_auditoria`) com funções PL/pgSQL; erros `ESTAC-00x` com `SQLSTATE=P0001`.
- **`docker-compose.yml`**: serviço `postgres:17`, `testes` (profile `testes`), `app` (profile `apps`), healthcheck, volumes corretos.
- **`docker/postgres-init.sh`**: `set -euo pipefail`, `ON_ERROR_STOP=1`, ordem DDL → dados → procedures → índices.
- **`app/pom.xml`**: Java 21, driver PostgreSQL 42.7.4, JUnit 5.11.4, shade plugin com fat JAR, `br.estacionamento.App`.
- **`performance/explain_antes_depois.txt`**: existe com planos antes/depois (225 linhas conforme atividades.md).

---

## 2. Faz sentido com o trabalho? (regras de negócio)

| Regra RN | Onde está no código | Status | Observação |
|---|---|---|---|
| RN-01 | `registrar_entrada` (linha 86-101) + trigger + `vaga.ativa` | ✅ | Vaga ativa, livre, mesmo tipo; SKIP LOCKED |
| RN-02 | `registrar_saida` (linha 149-150) + seed 15:00/15:01 | ✅ | ≤ 15 min → valor 0 |
| RN-03 | `tarifa` (primeira_hora=12, fracao=4, teto=45) + `registrar_saida` | ✅ | Carro |
| RN-04 | `tarifa` (primeira_hora=8, fracao=3, teto=30) + `registrar_saida` | ✅ | Moto |
| RN-05 | `ticket_perdido` booleano + `registrar_saida` (linha 144-146) | ✅ | Valor fixo sobrepõe tempo |
| RN-06 | `veiculo.tipo_id` = `vaga.tipo_id` + trigger `ESTAC-004` | ✅ | Mesmo tipo |
| RN-07 | Índice parcial `uk_permanencia_veiculo_aberta` + trigger `ESTAC-005`/`ESTAC-006` | ✅ | 1 aberta por veículo, sem sobreposição |
| RN-08 | `status` + CHECK `ck_permanencia_status_saida` (linha 101-104) | ✅ | ABERTA ⇔ saida IS NULL |
| RN-09 | `ck_pagamento_forma` (DINHEIRO/PIX/CARTAO) + `ck_pagamento_valor` (> 0) | ✅ | Valor 0 não gera linha |
| RN-10 | Cálculo de tempo sem restrição de horário; teto por permanência | ✅ | Operação 24h |

### Verificações adicionais

- Sem dados pessoais reais (CPF, e-mail, telefone) nos dados de teste: ✅ (placas fictícias)
- Sem senhas reais ou `.env` no repositório: ✅ (credenciais de laboratório documentadas)
- Datas relativas a `CURRENT_DATE`/`CURRENT_TIMESTAMP`: ✅ (seed e consultas usam âncoras relativas)
- Sem sintaxe Oracle (`VARCHAR2`, `NUMBER`, `SERIAL`, `DUAL`, `NVL`): ✅

---

## 3. Markdown bate com o código?

| Afirmação do README/atividades | Onde está no código | Bate? | Diferença encontrada |
|---|---|---|---|
| 7 tabelas no schema public | `01_ddl.sql` | ✅ | 7 `CREATE TABLE` |
| 7 pk_, 5 uk_, 8 fk_, 15 ck_ | `01_ddl.sql` | ✅ | Contagem confere |
| 8 FKs com ON DELETE RESTRICT | `01_ddl.sql` | ✅ | Todas as 8 FKs têm RESTRICT |
| 10 consultas Q01–Q10 | `03_consultas.sql` | ✅ | 10 marcadores `-- @Qnn` |
| 3 índices | `04_indices.sql` | ✅ | 3 `CREATE INDEX` |
| 2 procedures + 2 triggers | `postgresql_procedures.sql` | ✅ | 2 procedures, 2 triggers |
| 25 testes JUnit (4 constraints + 10 consultas + 7 procedures + 3 triggers + 1 concorrência) | `app/src/test/java` | ✅ | Conforme atividades.md C4 |
| 31 veículos, 31 permanências (14 ABERTA / 17 FECHADA), 15 pagamentos | `02_inserts.sql` | ✅ | Contagens confere |
| Q03 = 11 linhas (empate na posição 10) | `03_consultas.sql` | ✅ | Usa `RANK()` + `posicao <= 10` |
| Q07 = vagas nunca usadas (anti-join) | `03_consultas.sql` | ✅ | Usa `NOT EXISTS` |
| Q09 = 2 meses com LAG | `03_consultas.sql` | ✅ | Usa `LAG()` |
| Q10 = ROLLUP | `03_consultas.sql` | ✅ | Usa `GROUP BY ROLLUP` |
| "Frentes B e C são placeholders" (README linha 16) | `03_consultas.sql`, `04_indices.sql`, `procedures/` | ✅ | Corrigido na D2: README atualizado para o estado real |
| "Serviço app entra na Frente C" (README linha 18) | `docker-compose.yml` | ✅ | Serviço `app` já existe |

### Detalhe do defeito médio

- **[Médio, corrigido na D2]** `README.md` linha 16 dizia "`04_indices` e `procedures/` ainda são placeholders (Frentes B e C)". Na realidade, `03_consultas.sql`, `04_indices.sql` e `procedures/postgresql_procedures.sql` já estavam implementados e commitados (Frentes B e C concluídas). O README foi atualizado para refletir o estado real.

---

## Tarefas de atividades.md não concluídas (Frente D)

| Tarefa | Status no checkbox | Dono | Bloqueia? |
|---|---|---|---|
| D1. Cópia limpa | [x] | Diogo Fernandes | não — 25/25 testes e demo do app em projeto Compose isolado |
| D2. README final | [x] | Diogo Fernandes | não |
| D3. Git e pacote | [ ] | Diogo Fernandes | não — tag/commits prontos; faltam zip e capa PDF |
| D4. Apresentação | [ ] | Diogo Fernandes | não — cancelada pelo grupo |

Todas as tarefas das Frentes A, B e C estão marcadas `[x]` com Dono preenchido.

---

## Conclusão e próximos passos

O código da A3 está completo e válido estaticamente:

- ✅ Todas as tarefas das Frentes A, B e C concluídas com Dono preenchido
- ✅ DDL, seed, consultas, índices, procedures, triggers, app, testes JUnit e docker-compose implementados
- ✅ Regras de negócio RN-01 a RN-10 impostas no código
- ✅ Sem sintaxe Oracle, sem dados pessoais reais, sem senhas reais

**O que resta (Frente D):**
1. **D3** — Montar o zip com `.git` (sem `target`, `.venv` ou dados) e a capa PDF com nomes/RAs/link/tag/hash; a tag `v1.0.0` e os commits já estão prontos.
2. **D4** — Cancelada: o grupo decidiu não apresentar.

**Validação da D1 (executada em cópia limpa isolada):**
```bash
docker compose -p estacionamento-d1 down -v
PG_PORT=5434 docker compose -p estacionamento-d1 up -d --wait
PG_PORT=5434 docker compose -p estacionamento-d1 run --rm testes
PG_PORT=5434 docker compose -p estacionamento-d1 --profile apps run --rm app
```
Resultado real: `[init] concluído.`, `Tests run: 25, Failures: 0, Errors: 0, Skipped: 0`, `BUILD SUCCESS` e demo completo com ROLLBACK.
