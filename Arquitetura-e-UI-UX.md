# 🏗️ Arquitetura e Fluxo do Usuário — AddressFlow

A arquitetura do **AddressFlow** segue o modelo de aplicação em camada única (*Single Page Application* simplificada) construída sobre a tríade fundamental do desenvolvimento web frontend: HTML5 semântico, CSS3 para estilização desacoplada e JavaScript ES6+ para controle de estado e comportamento.

---

## 🧩 Integração de Componentes e Fluxo de Dados

A aplicação opera de forma descentralizada em relação a servidores de backend próprios, consumindo microsserviços externos e gerenciando o estado localmente:

1. **Camada de Visão (UI/UX):** Estruturada em HTML5 com injeção dinâmica de componentes via JavaScript (Cards de Usuários).
2. **Camada de Lógica e Estado (`app.js`):** Gerencia um array global de objetos em memória e encapsula as chamadas assíncronas de API.
3. **Camada de Persistência Local:** Utiliza a API de armazenamento de chaves e valores do navegador (`LocalStorage`) para garantir a persistência dos dados entre sessões.
4. **Camada de Serviços Externos:** Comunicação HTTP via protocolo `Fetch` com os servidores da **BrasilAPI** para resolução de endereços baseados em CEP.

---

## 🔄 Fluxo Operacional do Usuário (User Flow)

* **Entrada de Dados:** O usuário inicia a digitação no formulário. Ao preencher o campo CEP com 8 dígitos numéricos e mover o foco para outro elemento (`focusout`), o gatilho lógico é disparado.
* **Processamento Assíncrono:** A aplicação intercepta o evento, higieniza a string e dispara uma requisição `GET` assíncrona. Durante o processamento (`async/await`), o fluxo aguarda a resposta.
* **Tomada de Decisão (Sucesso vs. Falha):**
  * *Cenário Positivo (HTTP 200):* Os campos de Endereço, Bairro, Cidade e Estado são desbloqueados e preenchidos automaticamente com os dados retornados do JSON.
  * *Cenário Negativo (Erro/Inexistente):* O bloco `catch` captura a exceção, exibe um alerta de erro amigável ao usuário e mantém os campos livres para preenchimento manual corretivo.
* **Persistência do Ciclo CRUD:** Ao clicar em Salvar ou Atualizar, o array local é modificado, a string de renderização é reconstruída no DOM e o estado atualizado é persistido em disco via JSON binário no `LocalStorage`.