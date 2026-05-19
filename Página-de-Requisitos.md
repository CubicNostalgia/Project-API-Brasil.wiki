# 📋 Requisitos do Sistema — AddressFlow

Esta página detalha os Requisitos Funcionais (RF) e Não-Funcionais (RNF) do **AddressFlow**, mapeados diretamente a partir do código-fonte e das metas de governança estabelecidas para o projeto.

---

## 🟢 1. Requisitos Funcionais (RF)

Os Requisitos Funcionais descrevem as ações e comportamentos que o sistema deve executar.

| Código | Descrição | Prioridade | Origem / Código |
| :---: | :--- | :---: | :--- |
| **RF01** | O sistema deve capturar o evento de perda de foco (`focusout`) no campo de CEP e acionar a busca automatizada. | Alta | `app.js` (Event Listener CEP) |
| **RF02** | O sistema deve consumir os dados de endereço em tempo real através da **BrasilAPI (v2)**. | Alta | `app.js` (Função `buscarCEP`) |
| **RF03** | O formulário deve preencher automaticamente os campos de Endereço, Bairro, Cidade e Estado após o retorno positivo da API. | Alta | `app.js` (Manipulação do DOM) |
| **RF04** | O sistema deve permitir o cadastro (Create) de um usuário salvando seus dados e exibindo-os dinamicamente em formato de cartões (*Cards*). | Alta | `app.js` (Função `salvarUsuario`) |
| **RF05** | O sistema deve permitir a exclusão (Delete) de um usuário da lista e atualizar a interface imediatamente. | Alta | `app.js` (Função `excluirUsuario`) |
| **RF06** | O sistema deve permitir a edição (Update) de um registro, carregando os dados de volta para o formulário no topo da página e alternando os botões de ação. | Alta | `app.js` (Funções `editarUsuario` e `atualizarUsuario`) |
| **RF07** | O sistema deve alternar dinamicamente a identidade visual entre os modos Claro (*Light*) e Escuro (*Dark*). | Média | `index.html` / `style.css` / `app.js` |
| **RF08** | O sistema deve persistir as informações salvas no navegador para evitar a perda de dados ao atualizar a página (F5). | Média | *A implementar (Refactoring)* |

---

## 🟡 2. Requisitos Não-Funcionais (RNF)

Os Requisitos Não-Funcionais definem os critérios de qualidade, usabilidade, performance e restrições do sistema.

| Código | Descrição | Categoria | Justificativa |
| :---: | :--- | :---: | :--- |
| **RNF01** | **Interface Responsiva:** O layout deve utilizar Grid e Flexbox para fazer adaptação perfeita a dispositivos móveis e desktops. | Usabilidade | `style.css` (Media queries/Auto-fit) |
| **RNF02** | **Tratamento de Exceções:** Caso a API falhe ou retorne erro (como CEP inexistente), o sistema deve interceptar o erro usando `try/catch` e alertar o usuário. | Confiabilidade | `app.js` (Tratamento de rede) |
| **RNF03** | **Modo Estrito de Execução:** O código JavaScript deve ser executado em modo estrito para evitar vazamento de escopo global. | Manutenibilidade | `app.js` (`'use strict'`) |
| **RNF04** | **Performance Visual:** Efeitos visuais como Glassmorphism e desfoque de fundo devem utilizar aceleração de hardware e propriedades CSS nativas. | Desempenho | `style.css` (`backdrop-filter`) |