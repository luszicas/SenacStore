# 🛒 SenacStore - Sistema de Gerenciamento

Um sistema desktop completo para controle de estoque, usuários e gerenciamento de pedidos, focado em boas práticas de engenharia de software e arquitetura robusta.

## 💡 Sobre o Projeto

O **SenacStore** nasceu como um projeto prático para consolidar conhecimentos avançados em desenvolvimento .NET. 

A ideia principal foi fugir dos atalhos (como ORMs prontos) e colocar a mão na massa construindo uma **Arquitetura em 4 Camadas** bem definida, lidando diretamente com o banco de dados via **ADO.NET** e implementando um container próprio de **Injeção de Dependências (IoC)**.

O resultado é uma aplicação Windows Forms fluida, com navegação moderna baseada em *UserControls* dinâmicos, pronta para gerenciar desde o cadastro de produtos até o fluxo completo de pedidos.

---

## ✨ Principais Funcionalidades

* 🔐 **Autenticação:** Sistema de login seguro para controle de acesso.
* 📦 **Gestão de Estoque:** CRUD completo de Produtos e Categorias.
* 👥 **Controle de Usuários:** Gerenciamento de usuários e níveis de acesso (Admin, Vendedor, etc).
* 📝 **Gerenciamento de Pedidos:** Fluxo completo para criação e acompanhamento de vendas/pedidos.
* 🔄 **Interface Dinâmica:** Navegação estilo *Single-Page-Application* (SPA) adaptada para Desktop usando telas injetadas via código.

---

## 🧱 Arquitetura e Tecnologias

O projeto foi desenhado focando em organização, manutenibilidade e princípios **SOLID**, separando as responsabilidades nas seguintes camadas:

### 📂 Camadas do Projeto
* **SenacStore.UI:** Interface do sistema (Windows Forms). Responsável apenas por exibir dados e capturar interações.
* **SenacStore.Application:** Orquestra o fluxo de dados entre a interface e o domínio.
* **SenacStore.Domain:** Contém as entidades (Usuário, Produto, Pedido) e as regras de negócio.
* **SenacStore.Infrastructure:** Responsável pelo acesso ao banco via `Microsoft.Data.SqlClient`, além do container IoC manual e repositórios.

### 🏗️ Padrões e Conceitos Aplicados
* Repository Pattern
* Injeção de Dependência Manual
* Clean Architecture (Inspirado)
* Princípios SOLID
* ADO.NET puro (Sem ORM)

---

## 🚀 Como executar o projeto

O projeto é praticamente *Plug and Play*.

1.  **Clone o repositório**
    ```bash
    git clone [https://github.com/SEU-USUARIO/SenacStore.git](https://github.com/SEU-USUARIO/SenacStore.git)
    ```

2.  **Abra a solução**
    Abra o arquivo `.sln` no Visual Studio.

3.  **Restaure os pacotes NuGet**
    Caso o Visual Studio não faça automaticamente.

4.  **Defina o projeto de inicialização**
    Defina `SenacStore.UI` como *Startup Project*.

5.  **Execute**
    Pressione `F5` ou clique em *Start*.

> [!IMPORTANT]
> **🗄️ Banco de Dados:** O banco de dados e as tabelas são criados automaticamente na primeira execução através do `DatabaseInitializer`. Não é necessário rodar scripts manuais.

## 👨‍💻 Autor

Desenvolvido com ☕ por **Lucas Huerdo**.
