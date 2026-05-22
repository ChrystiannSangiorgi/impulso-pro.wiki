# Sprint 2 — Planejamento

> **Sprint:** 02
> **Início:** 22/05/2026
> **Término:** 05/06/2026
> **Capacidade:** 13 Story Points
> **Status:** Planejada

---

## Objetivo da Sprint

> *"Ao final desta sprint, o sistema possui colaboradores reais — importados via CSV, listados por unidade, ativáveis/inativáveis sem perda de histórico, e com perfil individual acessível pelo próprio colaborador."*

Esta sprint entrega a primeira funcionalidade visível para todos os perfis do sistema: o Gestor pode importar e gerenciar sua equipe, e o Colaborador consegue ver seus próprios dados. É a sprint que popula o sistema com pessoas — sem ela, sessões, treinamentos e desempenho não têm a quem pertencer.

---

## Sprint Backlog

| ID     | User Story                                      | Épico                   | Points | Prioridade |
|--------|-------------------------------------------------|-------------------------|--------|------------|
| US-025 | Como Gestor, quero baixar o template CSV        | EP-08 Integração RH     | 2      | 🔴 M       |
| US-006 | Como Gestor, quero importar colaboradores via CSV | EP-02 Colaboradores   | 5      | 🔴 M       |
| US-005 | Como Gestor, quero listar colaboradores         | EP-02 Colaboradores     | 3      | 🔴 M       |
| US-007 | Como Gestor, quero ativar/inativar colaborador  | EP-02 Colaboradores     | 2      | 🔴 M       |
| US-008 | Como Colaborador, quero ver meu perfil          | EP-02 Colaboradores     | 2      | 🟠 S       |
| **Total** |                                              |                         | **14** |            |

> **Nota:** US-006 e US-025 são co-dependentes e serão desenvolvidas juntas. US-025 é pré-requisito de US-006.

---

## Ordem de Desenvolvimento (por dependência técnica)

```
US-025 (Template CSV)
    ↓
US-006 (Importação CSV) ← popula o banco
    ↓
US-005 (Listagem) ← lê os dados importados
    ↓
US-007 (Ativar/Inativar) ← opera sobre dados listados
    ↓
US-008 (Perfil) ← colaborador consulta os próprios dados
```

---

## Detalhamento das User Stories

---

### US-025 — Template CSV para Importação

**Como** Gestor de RH,
**quero** baixar um arquivo CSV modelo,
**para** saber exatamente qual formato usar ao preparar a importação de colaboradores.

**Critérios de Aceitação:**
- [ ] Endpoint retorna arquivo CSV com cabeçalho correto para download
- [ ] Campos do template: `nome`, `email`, `telefone`, `cargo`, `departamento`, `unidade`
- [ ] Botão de download disponível na tela de importação do frontend

**Tasks de implementação:**
- [ ] `backend` — Criar rota `GET /colaboradores/template` que retorna arquivo CSV
- [ ] `frontend` — Criar botão "Baixar template" na tela de importação

---

### US-006 — Importação via CSV

**Como** Gestor de RH,
**quero** importar colaboradores a partir de um arquivo CSV,
**para** cadastrar múltiplos colaboradores de uma vez sem digitação manual.

**Critérios de Aceitação:**
- [ ] Sistema aceita upload de arquivo `.csv`
- [ ] Campos obrigatórios por linha: `nome`, `email`, `cargo`, `departamento`, `unidade`
- [ ] Relatório de importação exibe linhas importadas com sucesso e linhas com erro (com descrição do erro)
- [ ] E-mails duplicados são ignorados com aviso — sem erro crítico
- [ ] Colaboradores importados recebem senha temporária gerada automaticamente

**Tasks de implementação:**
- [ ] `backend` — Criar rota `POST /colaboradores/importar` que recebe upload de CSV
- [ ] `backend` — Implementar parser e validador de CSV linha a linha
- [ ] `backend` — Implementar geração de senha temporária + hash bcrypt
- [ ] `backend` — Retornar relatório JSON com `importados`, `ignorados` e `erros`
- [ ] `frontend` — Criar tela de importação com área de upload de arquivo
- [ ] `frontend` — Exibir relatório de resultado após a importação

---

### US-005 — Listagem de Colaboradores

**Como** Gestor de RH (Unidade ou Rede),
**quero** visualizar a lista de colaboradores da(s) minha(s) unidade(s),
**para** ter visão completa do quadro de pessoal.

**Critérios de Aceitação:**
- [ ] Lista exibe: nome, cargo, departamento e status (ativo/inativo)
- [ ] Gestor de Unidade vê apenas colaboradores da sua unidade
- [ ] Gestor da Rede vê colaboradores de todas as unidades, com filtro por unidade
- [ ] Lista é paginada (10 por página) e pesquisável por nome ou cargo

**Tasks de implementação:**
- [ ] `backend` — Criar rota `GET /colaboradores` com query params: `unidade_id`, `nome`, `cargo`, `page`, `limit`
- [ ] `backend` — Implementar filtro de escopo por perfil (Gestor de Unidade vê só a sua)
- [ ] `frontend` — Criar tela de listagem com tabela, busca e paginação
- [ ] `frontend` — Implementar filtro por unidade (visível apenas para Gestor da Rede)

---

### US-007 — Ativar / Inativar Colaborador

**Como** Gestor de RH,
**quero** ativar ou inativar um colaborador,
**para** gerenciar entradas e saídas sem excluir o histórico de treinamentos.

**Critérios de Aceitação:**
- [ ] Colaborador inativo não aparece em novas atribuições de treinamento
- [ ] Histórico de treinamentos do colaborador inativo é preservado
- [ ] Ação fica registrada no Log de Auditoria
- [ ] Inativação exige confirmação do usuário antes de executar

**Tasks de implementação:**
- [ ] `backend` — Criar rota `PATCH /colaboradores/{id}/status` (alterna `Atividade`)
- [ ] `backend` — Registrar ação no `Log_Auditoria` após alteração
- [ ] `frontend` — Adicionar toggle de status na listagem com modal de confirmação

---

### US-008 — Perfil do Colaborador

**Como** Colaborador,
**quero** visualizar meu perfil com dados pessoais e profissionais,
**para** verificar se minhas informações estão corretas no sistema.

**Critérios de Aceitação:**
- [ ] Exibe: nome, e-mail, telefone, cargo, departamento e unidade
- [ ] Colaborador não pode editar cargo, departamento ou unidade
- [ ] Colaborador pode solicitar correção de dados via campo de texto (registrado, sem edição direta)

**Tasks de implementação:**
- [ ] `backend` — Criar rota `GET /colaboradores/me` (usa o ID do token JWT)
- [ ] `frontend` — Criar página `/perfil` acessível para o perfil Colaborador
- [ ] `frontend` — Exibir dados de forma clara e não editável (exceto telefone, se aplicável)

---

## Decisões Técnicas desta Sprint

| Decisão | Justificativa |
|---------|--------------|
| Senha temporária gerada na importação | Colaboradores não são criados manualmente — a importação precisa criar credenciais válidas |
| Relatório de importação retornado via JSON | Permite o frontend exibir feedback rico sem precisar de lógica extra |
| Escopo de visibilidade aplicado no backend | Segurança: o frontend nunca filtra dados sensíveis — a API é a fonte de verdade |
| `GET /colaboradores/me` usa o token, não um `{id}` | Colaborador não pode consultar dados de outro colaborador passando um ID arbitrário |
| Inativação via `PATCH /status` sem exclusão | Preserva integridade referencial com tabelas de sessão, desempenho e presença |

---

## Riscos desta Sprint

| Risco | Mitigação |
|-------|-----------|
| CSV com formatos variados (vírgula vs ponto-e-vírgula, encoding) | Testar com arquivos reais do Excel; documentar encoding esperado (UTF-8) no template |
| Regra de escopo (Gestor de Unidade vs Rede) exigir refatoração do middleware | Projetar o filtro de escopo como serviço reutilizável desde o início |
| Geração de senha temporária precisar de fluxo de "primeiro acesso" | Registrar como US futura; por ora, senha temporária é gerada e enviada por fora |

---

## Definição de Pronto desta Sprint

Além da DoD geral do projeto, esta sprint está concluída quando:

- [ ] Gestor consegue baixar o template CSV e importar colaboradores com relatório de resultado
- [ ] Listagem de colaboradores funciona com paginação, busca e filtro por unidade
- [ ] É possível ativar e inativar um colaborador com confirmação e registro de auditoria
- [ ] Colaborador consegue acessar sua página de perfil com seus dados
- [ ] Toda a documentação desta sprint está publicada no GitHub (Wiki + Issues fechadas)

---

## Sprint Review (a preencher ao final)

**Data da Review:** _______________

**O que foi entregue:**

**O que não foi entregue e por quê:**

**Demo:**

---

## Sprint Retrospectiva (a preencher ao final)

**O que funcionou bem:**

**O que pode melhorar:**

**Ação para a próxima sprint:**