# 📘 Manual de Uso e Execução Local — AddressFlow

Este guia prático descreve os pré-requisitos e o passo a passo necessário para clonar, executar e testar todas as funcionalidades do **AddressFlow** em seu ambiente local de desenvolvimento.

---

## 📋 Pré-requisitos

Por se tratar de uma aplicação frontend estática e sem dependências de compilação de pacotes (como Node.js ou NPM), os únicos requisitos para rodar o projeto são:

1. Um navegador web moderno atualizado:
   - Google Chrome
   - Mozilla Firefox
   - Microsoft Edge
   - Safari

2. Um editor de código (como o **Visual Studio Code**) ou o Git instalado na máquina para realizar a clonagem do repositório.

---

## 🚀 Como Executar o Projeto Localmente

### Passo 1: Clonar o Repositório

Abra o terminal da sua máquina (Prompt de Comando, PowerShell ou Terminal do Mac/Linux) e execute o comando abaixo para clonar o projeto:

```bash
git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
```

---

### Passo 2: Acessar o Diretório

Entre na pasta criada para o projeto através do terminal:

```bash
cd NOME_DO_REPOSITORIO
```

---

### Passo 3: Inicializar a Aplicação

Você pode executar o projeto de duas formas distintas:

#### 🔹 Forma Direta

Navegue até a pasta do projeto pelo gerenciador de arquivos do sistema operacional e dê um duplo clique no arquivo `index.html` para abri-lo diretamente no navegador.

#### 🔹 Via VS Code (Recomendado)

1. Abra a pasta do projeto no VS Code.
2. Certifique-se de possuir a extensão **Live Server** instalada.
3. Clique com o botão direito sobre o arquivo `index.html`.
4. Selecione a opção **"Open with Live Server"**.

Ou utilize o botão **"Go Live"** localizado no rodapé do editor.

A aplicação será executada localmente em:

```txt
http://127.0.0.1:5500
```

---

## 🧪 Roteiro de Testes Funcionais

Para validar os critérios de sucesso estabelecidos na documentação do sistema, execute a sequência abaixo:

### 1️⃣ Teste do Tema Visual

Clique no interruptor (*switch*) contendo os ícones de Lua e Sol localizado no canto superior direito da tela.

Verifique se:

- As cores de fundo são alteradas corretamente;
- Os cards mudam de aparência;
- Os campos de entrada alternam entre os temas;
- A transição entre Modo Escuro e Modo Claro ocorre de forma fluida.

---

### 2️⃣ Teste de Automação de CEP

No campo **CEP**, digite um código postal válido contendo 8 dígitos, por exemplo:

```txt
06600025
```

ou utilizando máscara:

```txt
06600-025
```

Após isso:

- Clique fora do campo;
- Ou pressione a tecla `TAB`.

O sistema deverá:

- Executar uma requisição assíncrona em background;
- Consultar automaticamente a BrasilAPI;
- Preencher os campos:
  - Endereço
  - Bairro
  - Cidade
  - Estado

---

### 3️⃣ Teste do Módulo CRUD e Persistência

#### ➕ Criar Registro

1. Preencha os campos:
   - Nome
   - E-mail

2. Execute a busca do CEP.

3. Clique no botão **Salvar**.

Resultado esperado:

- Um novo card dinâmico deve surgir na seção inferior da interface contendo os dados estruturados do usuário.

---

#### ✏️ Atualizar Registro

1. Clique no botão **Editar** presente no card criado.

Resultado esperado:

- Os dados devem ser carregados novamente no formulário;
- O botão **Salvar** deve ser substituído pelo botão **Atualizar**.

2. Modifique o número residencial.
3. Clique em **Atualizar**.

---

#### 💾 Persistência Local

1. Pressione a tecla `F5` para recarregar a página.

Resultado esperado:

- Os registros previamente salvos devem continuar visíveis;
- Os dados devem permanecer intactos devido à integração com a API `LocalStorage`.

---

#### ❌ Exclusão de Registro

1. Clique no botão **Excluir** em qualquer card cadastrado.

Resultado esperado:

- O registro deve ser removido da interface;
- O item também deve ser removido da memória local do navegador.

---