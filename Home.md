# Barbearia — Sistema de Agendamento

> Trabalho final de Processo de Desenvolvimento de Software — Prof.ª Fabíola S. F. Pereira
> **Grupo 2:** Marcos Franco Oliveira Junior, Vitor Silva Guedson, Caio Machado e Alex Ribeiro da Mata

**Sumário** 
1. [Home](#1-home)
2. [Requisitos](#2-requisitos)
3. [Gestão do Projeto](#3-gestão-do-projeto)
4. [Análise e Projeto](#4-análise-e-projeto-do-software) 
5. [Conclusão](#5-conclusão)

---

# 1. Home
## O que é o sistema

Aplicação web para gestão de atendimentos em barbearias. O cliente se cadastra, consulta os serviços, marca horário com um barbeiro e acompanha/cancela seus agendamentos. O barbeiro consulta a fila do dia e atualiza o status de cada atendimento. O sistema impede automaticamente horários sobrepostos para o mesmo barbeiro.

| Papel | O que pode fazer |
|---|---|
| Cliente | Cadastrar-se, ver serviços, agendar, ver e cancelar os próprios agendamentos |
| Barbeiro | Cadastrar-se (com código de acesso da barbearia), ver a fila do dia, atualizar status |

Ciclo de vida do atendimento: `agendado` → `em atendimento` → `concluído`, ou `cancelado` (pelo cliente, só enquanto `agendado`).

## Motivação

O grupo decidiu escolher o software porque é de domínio simples e conhecido, adequado para focar no processo de desenvolvimento em si e não tanto na complexidade técnica.

## Como rodar

Pré-requisitos: Node.js 20+ e Git.

```bash
git clone https://github.com/marcofrano/Barbearia-PDS.git
cd Barbearia-PDS
npm install
npm run dev
```

Acesse `http://localhost:5173`. Código para cadastrar barbeiros: `BARBEARIA2026`.


---

# 2. Requisitos

## 2.1 Histórias de usuário e status de entrega


| ID | História | Sprint | Pontos | Entregue? |
|---|---|---|---|---|
| SCRUM-5 | Ajustes iniciais do projeto (repositório, stack, escopo e escrita do backlog) | 1 | 11 | Sim |
| SCRUM-10 | Como equipe de desenvolvimento, quero ter backend, frontend e banco criados e conectados, para construir as próximas funcionalidades sobre uma base que já funciona | 2 | 12 | Sim |
| SCRUM-11 | Como visitante, quero me cadastrar informando nome, e-mail, senha e papel (cliente ou barbeiro), para poder usar o sistema | 2 | 15 | Sim |
| SCRUM-12 | Como usuário cadastrado, quero entrar com e-mail e senha, para acessar as funcionalidades do meu papel | 2 | 13 | Sim |
| SCRUM-13 | Como cliente, quero ver os serviços disponíveis com duração e valor, para escolher o que vou agendar | 3 | 8 | Sim |
| SCRUM-14 | Como cliente, quero escolher serviço, barbeiro, data e hora de início, para reservar meu atendimento | 3 | 17 | Sim |
| SCRUM-15 | Como cliente, quero que o sistema impeça horários já ocupados, para que não existam agendamentos sobrepostos para o mesmo barbeiro | 3 | 10 | Sim |
| SCRUM-16 | Como cliente, quero ver meus agendamentos, para acompanhar o que marquei | 3 | 9 | Sim |
| SCRUM-17 | Como barbeiro, quero ver a fila de atendimentos do dia, para me organizar durante o expediente | 4 | 12 | Sim |
| SCRUM-18 | Como cliente, quero cancelar um agendamento meu, para liberar o horário caso eu não possa comparecer | 4 | 10 | Sim |
| SCRUM-19 | Como barbeiro, quero atualizar o status de cada atendimento, para refletir o andamento do dia | 4 | 10 | Sim |

### Critérios de aceite principais

- **Cadastro:** nome obrigatório; e-mail válido e único; senha ≥ 6 caracteres; barbeiro exige código de acesso; senha salva como hash.
- **Login:** mensagem única "E-mail ou senha incorretos." para e-mail inexistente ou senha errada.
- **Agendar:** campos obrigatórios; sem data passada; término = início + duração do serviço; nasce como `agendado`.
- **Conflito:** `novo.inicio < existente.fim E novo.fim > existente.inicio`; cancelados são ignorados; encostar (fim = início) não conflita; erro `409`.
- **Cancelar:** só o próprio cliente, só se `agendado`.
- **Status:** só o barbeiro responsável; uma etapa por vez, sem voltar; `concluído` e `cancelado` são finais.

## 2.2 Requisitos não funcionais

| Categoria | Requisito |
|---|---|
| Segurança | Senhas armazenadas apenas como hash (`bcryptjs`); mensagem de login que não revela e-mails existentes |
| Consistência | E-mail único validado no service e reforçado por `UNIQUE` no banco |
| Usabilidade | Menu e rotas mostram apenas o que o papel do usuário pode acessar |
| Portabilidade | Banco SQLite em arquivo único, sem servidor; roda com Node.js 20+ |
| Simplicidade de setup | `npm install` + `npm run dev` sobe tudo |


---

# 3. Gestão do Projeto

## 3.1 Metodologia

Scrum, com backlog de 10 histórias em 4 sprints, gerenciado no Jira.

- Commits pequenos com a chave do Jira
- Pull Request para a `main`

## 3.2 Papéis do grupo

| Integrante | Papel |
|---|---|
| Marcos Franco Oliveira Junior | PO |
| Vitor Silva Guedson | Scrum Master e Dev |
| Caio Machado | Dev |
| Alex Ribeiro da Mata | Dev |

## 3.3 Números do projeto

| Item | Valor |
|---|---|
| Kick-off | 21/10/2026 |
| Workshop de requisitos | 26/10/2026 |
| Total de sprints | 4 |
| Término do desenvolvimento | 29/11/2026 |
| Entrega da Wiki | 02/12/2026 |
| Histórias no backlog | 11 (1 de ajustes iniciais + 10 do sistema) |
| Subtarefas | 49 |
| Pontos totais (Fibonacci) | 127 |
| Commits | 57 |
| Cerimônias | Kick-off, workshop de requisitos, 3 plannings (Sprints 2, 3 e 4), 3 reviews (Sprints 2, 3 e 4) e entrega final com seminário |

| Sprint | Período | Planning | Review | Foco | Histórias | Subtarefas | Pontos |
|---|---|---|---|---|---|---|---|
| 1 | 28/10 – 02/11 | — | — | Ajustes iniciais e montagem do backlog | 1 | 4 | 11* |
| 2 | 04/11 – 11/11 | 03/11 | 12/11 | Estrutura base, cadastro e login | 3 | 15 | 40 |
| 3 | 14/11 – 22/11 | 13/11 | 23/11 | Catálogo, agendamento, conflito e meus agendamentos | 4 | 18 | 44 |
| 4 | 25/11 – 29/11 | 24/11 | 30/11 | Painel do barbeiro, cancelamento e status | 3 | 12 | 32 |

## 3.4 Transbordos de tarefas

Não houve transbordo de tarefas. Algumas histórias exigiram mais do que outras, mas sem transbordos.

## 3.5 Backlog inicial × backlog final

**Backlog inicial (fim da Sprint 1):** a Sprint 2 planejada (SCRUM-10 a SCRUM-12) e as outras 7 histórias no backlog, todas "A fazer".

![Backlog inicial ao fim da Sprint 1](docs/img/backlog-inicial.png)

**Backlog final (fim da Sprint 4):** vazio, nenhuma história ficou pendente.

![Backlog final ao fim da Sprint 4](docs/img/backlog-final.png)

Tudo que foi planejado foi executado, apesar de algumas features terem sido mais difíceis que outras no âmbito da implementação.

---

# 4. Análise e Projeto do Software

## 4.1 Projeto arquitetural

Arquitetura **cliente–servidor** com backend **em camadas**.

```mermaid
flowchart LR
    U[Navegador<br/>React + Vite] -- "HTTP / JSON" --> R[Routes]
    subgraph Backend [Backend Node.js + Express]
        R --> C[Controller]
        C --> S[Service<br/>regras de negócio]
        S --> P[Repository]
    end
    P --> DB[(SQLite)]
```

| Camada | Responsabilidade |
|---|---|
| Routes | Liga cada URL a um método do controller |
| Controller | Recebe a requisição, chama o service, devolve a resposta HTTP |
| Service | Regras de negócio e validações |
| Repository | Consultas SQL de uma entidade |
| Models | Classes de domínio |

Erros de negócio são lançados como `ErroDeNegocio` (código HTTP + mensagem) e convertidos em `{ "erro": "mensagem" }` por um tratador central em `app.js`.

Visão de implantação:

```mermaid
flowchart LR
    B[Navegador] -->|:5173| F[Vite dev server<br/>Frontend]
    F -->|API REST| A[Node + Express]
    A --> D[(Arquivo SQLite)]
```

## 4.2 Projeto de componentes

### Diagrama de classes (domínio)

```mermaid
classDiagram
    class Usuario {
        id
        nome
        email
        senhaHash
    }
    class Cliente
    class Barbeiro
    class Servico {
        nome
        duracaoMin
        valor
    }
    class Agendamento {
        inicio
        fim
        status
    }
    Usuario <|-- Cliente
    Usuario <|-- Barbeiro
    Cliente "1" --> "*" Agendamento
    Barbeiro "1" --> "*" Agendamento
    Servico "1" --> "*" Agendamento
```

### Componentes do backend

```mermaid
flowchart TB
    subgraph Backend
        UC[UsuarioController] --> US[UsuarioService] --> UR[UsuarioRepository]
        SC[ServicoController] --> SS[ServicoService] --> SR[ServicoRepository]
        AC[AgendamentoController] --> AS[AgendamentoService] --> AR[AgendamentoRepository]
        AS --> DH[utils/dataHora]
        AS --> ST[statusAgendamento]
    end
```

### Componentes do frontend

| Tipo | Módulos |
|---|---|
| Páginas | Login, Cadastro, InicioCliente, Servicos, Agendar, MeusAgendamentos, PainelBarbeiro |
| Componentes | Menu, RotaProtegida |
| Serviços | `api.js` (chamadas à API com `fetch`) |
| Estado global | `AuthContext.jsx` (React Context + localStorage) |

### Endpoints

| Método | Rota | Função |
|---|---|---|
| POST | `/api/usuarios` | Cadastro |
| POST | `/api/login` | Login |
| GET | `/api/servicos` | Catálogo |
| GET | `/api/barbeiros` | Lista de barbeiros |
| POST | `/api/agendamentos` | Agendar |
| GET | `/api/agendamentos?clienteId=` | Meus agendamentos |
| PATCH | `/api/agendamentos/:id/cancelar` | Cancelar |
| GET | `/api/barbeiro/agenda?barbeiroId=&data=` | Fila do dia |
| PATCH | `/api/agendamentos/:id/status` | Atualizar status |

### Máquina de estados do agendamento

```mermaid
stateDiagram-v2
    [*] --> agendado
    agendado --> em_atendimento: barbeiro
    em_atendimento --> concluido: barbeiro
    agendado --> cancelado: cliente
    concluido --> [*]
    cancelado --> [*]
```

---

# 5. Conclusão

## Lições aprendidas

- **Processo:** Scrum em sprints curtas e priorização do backlog ajudaram a entregar tudo; definir o escopo "fora do projeto" cedo evitou aumento de escopo.
- **Desenvolvimento:** arquitetura em camadas facilitou dividir o trabalho entre os integrantes e testar regras de negócio isoladamente.

## Dificuldades encontradas

Conciliar prazos de sprint com outras disciplinas, divisão de tarefas, MUITOS conflitos de merge, aprender a usar o Jira.

## Trabalhos futuros

Itens fora do escopo que poderiam virar próximas histórias: autenticação com JWT, notificações, pagamento, área de administrador, cadastro de serviços pela interface.
