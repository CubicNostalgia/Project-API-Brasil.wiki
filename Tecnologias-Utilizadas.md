# 🛠️ Tecnologias Utilizadas e Justificativas Técnicas

O ecossistema tecnológico do **AddressFlow** foi selecionado com foco em performance pura no lado do cliente, portabilidade de código e conformidade com padrões modernos da Web W3C, eliminando dependências complexas de frameworks pesados (como React ou Angular) para manter o projeto leve e de alta manutenibilidade.

---

## 💻 Stack de Desenvolvimento Frontend

### HTML5 (Estruturação Semântica)
* **Aplicação:** Construção do formulário, inputs de dados e containers de exibição.
* **Justificativa:** Uso de tags semânticas nativas (`<main>`, `<section>`, `<datalist>`) que garantem melhor acessibilidade e indexação estrutural.

### CSS3 (Estilização Avançada e Design System)
* **Aplicação:** Layout responsivo, Glassmorphism, animações de foco e controle de temas (*Dark/Light*).
* **Justificativa:** Centralização de estilo através de Variáveis CSS (`--bg`, `--text`), permitindo a alternância completa de temas de cores modificando apenas uma classe no elemento `<body>`. O uso de `backdrop-filter` entrega uma interface moderna e fluida sem necessidade de carregar imagens pesadas de fundo.

### JavaScript ES6+ (Motor Lógico)
* **Aplicação:** Manipulação ativa do DOM, escuta de eventos, controle do ciclo CRUD e requisições HTTP.
* **Justificativa:** Adoção do modo estrito (`'use strict'`) para prevenção de falhas de escopo global. Utilização de `async/await` para simplificar a leitura de fluxos assíncronos em substituição ao encadeamento complexo de Promises (`.then()`).

---

## 🌐 Serviços e Ferramental de Engenharia

### BrasilAPI
* **Aplicação:** Provedor de dados cadastrais de CEP.
* **Justificativa:** API REST pública, gratuita, de altíssima velocidade e estabilidade, que dispensa o uso de tokens de autenticação privados expostos no frontend, fornecendo dados em conformidade com o formato JSON v2.

### Git & GitHub Eco (Versionamento e Governança)
* **Aplicação:** Versionamento de código, controle de histórico de commits, gestão Kanban e documentação técnica.
* **Justificativa:** Uso de ramificações e controle de progresso granular via GitHub Issues, vinculando commits a entregáveis acadêmicos claros, demonstrando conformidade com as práticas modernas de governança corporativa de TI.