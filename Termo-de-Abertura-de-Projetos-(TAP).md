# 📌 TAP — Termo de Abertura do Projeto

O **Termo de Abertura do Projeto (TAP)** formaliza o início do desenvolvimento do **AddressFlow**, estabelecendo suas diretrizes, escopo, cronograma inicial e critérios de sucesso. Ele serve como a "fonte única da verdade" para o planejamento no GitHub Projects.

---

## 📖 1. Descrição do Projeto
O **AddressFlow** é uma aplicação web voltada para a otimização da experiência do usuário (UX) em fluxos de cadastro. O sistema realiza o consumo em tempo real da **BrasilAPI** para automatizar o preenchimento de campos de endereço (Rua, Bairro, Cidade e Estado) a partir do CEP informado pelo usuário. 

Além da busca inteligente, a aplicação conta com gerenciamento de estado local para permitir a manipulação completa dos dados cadastrados (CRUD).

---

## 🎯 2. Objetivos

### 2.1 Objetivo Geral
Desenvolver uma aplicação frontend responsiva e de alta performance, capaz de consumir APIs públicas para automação de formulários, aplicando boas práticas de arquitetura de software, versionamento e gestão ágil de projetos.

### 2.2 Objetivos Específicos
* Implementar integração assíncrona com a **BrasilAPI (v1/cep)**.
* Automatizar 100% o preenchimento de campos de endereço após a inserção de um CEP válido.
* Desenvolver uma interface limpa, intuitiva e totalmente responsiva.
* Construir as operações de CRUD (Criar, Ler, Atualizar e Deletar) para persistência em memória/local.
* Utilizar o **GitHub Projects** como ferramenta oficial de Kanban e governança de tarefas.

---

## 👥 3. Stakeholders e Papéis

| Stakeholder | Papel no Projeto | Responsabilidade Principal |
| :--- | :--- | :--- |
| **Professora Orientadora** | Cliente / Sponsor | Avaliação técnica, validação de requisitos e critérios de sucesso. |
| **Equipe de Desenvolvimento** | Dev Team / Scrum Master | Arquitetura, codificação, versionamento e documentação. |
| **Usuário Final** | Consumidor do Sistema | Utilização da interface para cadastros rápidos e sem erros de digitação. |

---

## 🛠️ 4. Matriz de Tecnologias

| Tecnologia | Categoria | Finalidade no Projeto |
| :--- | :--- | :--- |
| **HTML5** | Estruturação | Marcação semântica dos formulários e componentes. |
| **CSS3** | Estilização | Design responsivo, UI moderna e transições de interface. |
| **JavaScript (ES6+)** | Lógica | Manipulação do DOM, requisições assíncronas (`fetch`/`async-await`) e lógica do CRUD. |
| **BrasilAPI** | Serviço Externo | API REST pública para consulta de dados de CEP. |
| **Git & GitHub** | Versionamento | Controle de versão de código e histórico de commits. |
| **GitHub Projects** | Gestão | Planejamento ágil, backlog de tarefas e fluxo Kanban. |

---

## 📋 5. Escopo do Projeto

### 🟢 O que ESTÁ no Escopo (In-Scope)
* Formulário de cadastro com validação de campos obrigatórios.
* Consulta automática de CEP via BrasilAPI disparada por evento (`blur` ou quantidade de caracteres).
* Tabela/Lista dinâmica para visualização dos usuários cadastrados.
* Funcionalidades de edição e exclusão de registros na listagem.
* Design responsivo adaptável a dispositivos móveis e desktops.

### 🔴 O que NÃO ESTÁ no Escopo (Out-of-Scope)
* Sistema de autenticação (Login/Senha) de usuários.
* Banco de dados relacional ou não-relacional (PostgreSQL, MySQL, etc.).
* Backend próprio para regras de negócio complexas.
* Integração com múltiplos provedores de CEP além da BrasilAPI.

---

## 📅 6. Cronograma Inicial Estimado

| Fase / Semana | Atividade Principal | Entregável Esperado |
| :---: | :--- | :--- |
| **Semana 1** | Planejamento e UI Design | TAP na Wiki, setup do GitHub Projects e protótipo estrutural. |
| **Semana 2** | Desenvolvimento Frontend Base | Estrutura HTML semântica e estilização dos formulários. |
| **Semana 3** | Integração com API | Lógica de consumo da BrasilAPI e preenchimento automático. |
| **Semana 4** | Engenharia do CRUD | Persistência local dos dados cadastrados e tabela de exibição. |
| **Semana 5** | Refinamento e Responsividade | Ajustes de UX, tratamento de erros da API e design mobile. |
| **Semana 6** | Documentação e Fechamento | Finalização da Wiki (Roadmap, Requisitos) e entrega do projeto. |

---

## ⚠️ 7. Análise de Riscos

| Risco Identificado | Impacto | Plano de Mitigação (Contramedida) |
| :--- | :---: | :--- |
| Instabilidade ou queda na BrasilAPI | **Alto** | Implementar tratamento de erro amigável (`try/catch`) e permitir preenchimento manual caso a API falhe. |
| Atraso no cronograma de desenvolvimento | **Médio** | Priorizar as features essenciais (MVP) usando as colunas de prioridade no GitHub Projects. |
| Incompatibilidade de layout em telas menores | **Médio** | Adotar a metodologia *Mobile-First* ou testar break-points utilizando as ferramentas de desenvolvedor do navegador desde o início. |

---

## ✅ 8. Critérios de Sucesso

O projeto **AddressFlow** será considerado bem-sucedido e concluído quando atingir os seguintes marcos:
1. **Funcionalidade Core:** O preenchimento do endereço através do CEP funcionar de forma instantânea e sem travamentos.
2. **Robustez:** O sistema não quebrar caso o usuário digite um CEP inexistente (exibição de alerta visual).
3. **Qualidade de Código:** Repositório organizado, com histórico de commits claros e sem códigos mortos comentados.
4. **Governança:** GitHub Projects 100% atualizado, refletindo o real estado das tarefas (To Do, In Progress, Done).
5. **Documentação:** Wiki preenchida com a arquitetura e fluxos propostos.