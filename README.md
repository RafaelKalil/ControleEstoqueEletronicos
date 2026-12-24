# 🔌 Controle de Estoque de Eletrônicos (Java Swing)

Aplicação desktop desenvolvida em **Java** com **Java Swing** para gerenciamento de estoque de componentes e equipamentos eletrônicos, incluindo controle de acesso com cadastro, edição de usuários e gerenciamento de senhas.

---

## 🛠️ Tecnologias e Ferramentas

<p align="left">
  <img align="center" alt="Java" height="35" width="45" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg">
  <img align="center" alt="NetBeans" height="35" width="45" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/netbeans/netbeans-original.svg">
  <img align="center" alt="Eclipse" height="35" width="45" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/eclipse/eclipse-original.svg">
</p>

* **Linguagem:** Java (JDK 8+)
* **Interface Gráfica:** Java Swing (`JFrame`, `JTable`, `JOptionPane`, etc.)
* **IDE:** Apache NetBeans (compatível com importação em Eclipse)
* **Persistência:** Arquivos locais / banco de dados (ajustar conforme a configuração do projeto)

---

## ⚙️ Funcionalidades

* **Gestão de Usuários e Senhas:** Cadastro de usuários, autenticação/login, edição de dados e atualização de credenciais.
* **Controle de Estoque de Eletrônicos:** Cadastro, consulta, edição e movimentação de itens do inventário.
* **Organização em Camadas / Telas:** Separação entre interface gráfica, regras de negócio e persistência.

---

# Relatório Técnico: Sistema de Controle de Estoque de Eletrônicos



## 1. Introdução e Objetivo do Sistema

O **Sistema de Controle de Estoque de Produtos Eletrônicos** foi desenvolvido para atender à necessidade de gerenciamento ágil, seguro e preciso de itens de tecnologia (Smartphones, Notebooks, Acessórios e Eletrônicos em geral). 

O objetivo principal da aplicação é fornecer uma interface gráfica intuitiva em Java Swing para autenticação de administradores, movimentação de entrada/saída de saldo em estoque, aplicação e reversão de descontos individuais por item, alteração direta de valor unitário e auditoria contínua por meio do registro de histórico de transações persistido em arquivo local (`.txt`).

O projeto foi estruturado segundo os princípios de Orientação a Objetos (POO), priorizando a **simplicidade, legibilidade e ausência de redundâncias no código**.



## 2. Arquitetura e Organização do Projeto

A aplicação adota o padrão de arquitetura em camadas (**MVC - Model, View, Controller**), separada nos seguintes pacotes:

```
src/
 ├── modelo/
 │    ├── Usuario.java              (Superclasse abstrata base)
 │    ├── Administrador.java        (Subclasse de Usuario - Herança e Polimorfismo)
 │    ├── ProdutoEletronico.java    (Modelo único e desacoplado de produto)
 │    └── Transacao.java            (Objeto de registro de auditoria)
 ├── controle/
 │    └── GerenciadorEstoque.java   (Regras de negócio e persistência em TXT)
 └── visao/
      ├── TelaAcesso.java           (Interface Swing de Login e Cadastro)
      ├── TelaEstoque.java          (Interface Swing Principal com JTable)
      └── IniciarSistema.java       (Classe com o método main)
```

### Decisões Arquiteturais Relevantes:
1. **Modelo Único de Produto (`ProdutoEletronico`):** Em vez de criar subclasses redundantes para cada categoria de produto (ex.: `Smartphone`, `Notebook`), utilizou-se uma única classe genérica e altamente configurável contendo atributos de especificação (`categoria`, `detalhe`, `garantiaMeses`). Isso elimina a duplicação desnecessária de código mantendo total flexibilidade.
2. **Hierarquia de Acesso (`Usuario` $\rightarrow$ `Administrador`):** A Herança e o Polimorfismo foram aplicados onde fazem sentido lógico: na gestão de identidades e acessos.
3. **Persistência Leve em Arquivo de Texto (`historico_transacoes.txt`):** As transações são persistidas em disco utilizando `BufferedWriter` e `FileWriter` em modo *append*. Isso garante baixíssimo consumo de memória, inicialização rápida e facilidade de verificação sem dependência de bancos de dados externos.


## 3. Demonstração dos Conceitos de POO Aplicados

| Conceito de POO | Onde e Como foi Aplicado no Código | Justificativa Pedagógica / Defesa |
| :--- | :--- | :--- |
| **Classes e Objetos** | `ProdutoEletronico`, `Administrador`, `Transacao`, `GerenciadorEstoque`. | Representam as entidades do domínio. Objetos são instanciados dinamicamente à medida que o usuário opera o sistema. |
| **Atributos e Métodos** | Atributos como `precoBase`, `quantidade`, `percentualDesconto`; Métodos como `aplicarDesconto()`, `removerDesconto()`, `atualizarPrecoBase()`. | Atributos retêm o estado interno e métodos executam operações e regras sobre esses dados. |
| **Encapsulamento** | Todos os atributos das classes de modelo são `private`. O acesso e modificação ocorrem exclusivamente por getters/setters e métodos de negócio com validação interna. | Evita estados inválidos (ex.: impede valores negativos de quantidade ou preço menor ou igual a zero). |
| **Construtores** | Presentes em todas as classes de modelo (ex.: `public ProdutoEletronico(...)`). | Garantem a inicialização correta dos objetos com valores válidos desde o momento da instanciação. |
| **Herança** | `public class Administrador extends Usuario` | A subclasse `Administrador` reutiliza todos os atributos (`login`, `senha`, `nome`) e comportamentos da superclasse `Usuario`. |
| **Polimorfismo** | Anotação `@Override` no método `public String getPerfil()` em `Administrador`. | A superclasse abstrata `Usuario` define o contrato `getPerfil()`, e a subclasse fornece sua implementação específica em tempo de execução. |
| **Relacionamento / Agregação** | `GerenciadorEstoque` mantém listas (`List<ProdutoEletronico>`, `List<Usuario>`, `List<Transacao>`). | A classe controladora coordena a inter-relação entre o modelo de dados e a camada visual Swing. |



## 4. Diagrama da Hierarquia de Classes (Representação Textual / Mermaid)

```
              ┌──────────────────────────────────────┐
              │          <<Abstract Class>>          │
              │               Usuario                │
              ├──────────────────────────────────────┤
              │ - login: String                      │
              │ - senha: String                      │
              │ - nome: String                       │
              ├──────────────────────────────────────┤
              │ + autenticar(senha: String): boolean │
              │ + getPerfil(): String (Abstract)     │
              └──────────────────┬───────────────────┘
                                 │
                                 │ (extends)
                                 ▼
              ┌──────────────────────────────────────┐
              │            Administrador             │
              ├──────────────────────────────────────┤
              │ (Herda todos os atributos de Usuario)│
              ├──────────────────────────────────────┤
              │ + getPerfil(): String (@Override)    │
              └──────────────────────────────────────┘
```



## 5. Algoritmo e Fluxograma do Funcionamento do Sistema

### Fluxo de Execução Passo a Passo:
1. **Inicialização:** A classe `IniciarSistema` instancia o `GerenciadorEstoque` (carregando dados iniciais em memória) e exibe a `TelaAcesso`.
2. **Autenticação:** O usuário informa `login` e `senha`. Se for válido, o `usuarioLogado` é mantido na memória e a `TelaEstoque` abre; caso contrário, exibe aviso de erro.
3. **Operações na Interface (`TelaEstoque`):**
   * **Cadastro:** O administrador insere os dados de um novo item. O sistema valida se o código já existe.
   * **Movimentação:** Ao selecionar um item na `JTable` e clicar em Entrada (`+`) ou Saída (`-`), o saldo de quantidade é ajustado.
   * **Desconto Individual Reversível:** O usuário informa um percentual de desconto. O preço atual é recalculado. Clicar em "Reverter Desconto" zera o percentual e restaura o preço base original.
   * **Alteração de Preço Unitário:** Permite modificar diretamente o preço base sem precisar apagar e re-cadastrar o item.
4. **Registro e Auditaria (TXT):** Todas as ações acima invocam internamente o método `registrarTransacao(...)`, que adiciona o evento na lista do histórico e anexa uma linha formatada no arquivo `historico_transacoes.txt`.

### Fluxograma do Algoritmo

```text
               +-----------------------+
               |  Início do Programa   |
               +-----------+-----------+
                           |
                           v
               +-----------------------+
               |  Exibe TelaAcesso     |
               +-----------+-----------+
                           |
            +--------------+--------------+
            |                             |
            v                             v
  [ Cadastrar Admin ]            [ Informar Login/Senha ]
            |                             |
            v                             v
  (Salva Administrador)         { Credenciais válidas? }
            |                     /                  \
            +---> (Retorna)      /                    \
                            Não /                      \ Sim
                               v                        v
                    [ Mensagem de Erro ]       [ Abre TelaEstoque ]
                                                        |
                                                        v
                                              [ Exibe JTable com Itens ]
                                                        |
       +--------------------+--------------------+------+--------------------+
       |                    |                    |                           |
       v                    v                    v                           v
[ Novo Produto ]    [ Entrada/Saída ]    [ Desconto/Preço ]         [ Ver Histórico ]
       |                    |                    |                           |
       v                    v                    v                           v
 (Valida Código)    (Valida Quantidade)  (Valida Percentual)        (Lê arquivo .txt)
       |                    |                    |                           |
       +--------------------+--------------------+                           v
                            |                                        [ Exibe Janela ]
                            v
               +----------------------------+
               | Registrar objeto Transacao |
               +-------------+--------------+
                             |
                             v
               +----------------------------+
               | Anexa linha no TXT local   |
               | (historico_transacoes.txt) |
               +-------------+--------------+
                             |
                             v
               +----------------------------+
               |   Atualiza JTable e Tela   |
               +----------------------------+
```
---

## 🚀 Como Executar

1. Baixe ou clone o repositório.
2. Abra o projeto no **Apache NetBeans** (ou importe o `src/` no **Eclipse**).
3. Verifique se há arquivo de configuração/dados de exemplo antes de rodar.
4. Execute a classe principal com `main(String[] args)`.

---

## 🔒 Observação de Segurança

Este repositório é para fins educacionais e de portfólio; utilize credenciais fictícias para testes e não publique hashes/senhas de ambientes reais.

---

## 👨‍💻 Autor

Desenvolvido por **Rafael Kalil**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rafael-k-334774242)
[![Lattes](https://img.shields.io/badge/Currículo_Lattes-1F1F1F?style=flat-square)](https://lattes.cnpq.br/0915054207107331)
