# 💳 Sistema Bancário em Python

Um sistema bancário desenvolvido em Python utilizando conceitos de Programação Orientada a Objetos (POO), permitindo gerenciamento de clientes, contas bancárias, depósitos, saques e extrato de transações diretamente pelo terminal.

Este projeto foi desenvolvido durante um bootcamp de Python com foco em backend e orientação a objetos, servindo como prática para consolidar fundamentos importantes da linguagem e da arquitetura de sistemas. 🐍

---

# 🚀 Funcionalidades

✅ Cadastro de usuários
✅ Criação de contas correntes
✅ Depósitos bancários
✅ Saques com limite diário
✅ Exibição de extrato
✅ Histórico de transações
✅ Listagem de contas cadastradas
✅ Controle de saldo
✅ Tratamento básico de erros de entrada
✅ Sistema executado via terminal

---

# 🎓 Objetivo do Projeto

O principal objetivo deste projeto foi praticar conceitos fundamentais de desenvolvimento backend utilizando Python e Programação Orientada a Objetos.

Durante o desenvolvimento, foram aplicados conceitos como:

* Classes e Objetos
* Herança
* Encapsulamento
* Classes Abstratas (`ABC`)
* Métodos Abstratos (`@abstractmethod`)
* Métodos de Classe (`@classmethod`)
* Propriedades (`@property`)
* Organização de código
* Manipulação de datas com `datetime`
* Tratamento de exceções
* Estruturação de regras de negócio

Este projeto faz parte da minha evolução prática durante os estudos em Python.

---

# 🛠️ Tecnologias Utilizadas

* Python
* Biblioteca `datetime`
* Biblioteca `textwrap`
* Biblioteca `abc`

---

# 📂 Estrutura do Projeto

```bash id="jv63fd"
📦 POO_bank_system_project
 ┣ 📜 main.py
```

---

# ▶️ Como Executar o Projeto

## 1. Clone o repositório

```bash id="0m9sgs"
git clone https://github.com/LucasHenrique-d/POO_bank_system_project
```

---

## 2. Acesse a pasta do projeto

```bash id="d76ywm"
cd POO_bank_system_project
```

---

## 3. Execute o sistema

```bash id="9jv37s"
python main.py
```

---

# 📋 Menu do Sistema

```bash id="0k0jlwm"
=============== MENU ================
[d] Depositar
[s] Sacar
[e] Extrato
[nc] Nova conta
[lc] Listar contas
[nu] Novo usuário
[q] Sair
```

---

# 💰 Regras de Negócio

## Saques

* Máximo de 3 saques por conta
* Limite de R$ 500,00 por saque
* Não permite saque sem saldo suficiente

## Depósitos

* Apenas valores positivos são aceitos

## Clientes

* Não é permitido cadastrar CPFs duplicados

---

# 🏗️ Estrutura das Classes

## Cliente

Responsável pelos dados do cliente e gerenciamento das contas bancárias.

## PessoaFisica

Especialização da classe `Cliente`, adicionando:

* Nome
* CPF
* Data de nascimento

## Conta

Classe base responsável pelas operações bancárias.

## ContaCorrente

Herda de `Conta` e implementa:

* Limite de saque
* Controle de quantidade máxima de saques

## Historico

Responsável por armazenar todas as transações realizadas.

## Transacao

Classe abstrata utilizada como base para:

* `Deposito`
* `Saque`

---

# 📸 Exemplo de Uso

```bash id="2ok9c3"
Informe o CPF do cliente:
12345678900

Informe o valor do depósito:
500

=== Depósito realizado com sucesso! ===
```

---

# 🔧 Melhorias Aplicadas na Refatoração

Durante a refatoração do projeto, foram realizadas melhorias como:

✅ Atualização do uso de métodos abstratos
✅ Tratamento de erros com `try/except`
✅ Correção da formatação de datas
✅ Melhoria na organização do código
✅ Padronização de mensagens do sistema
✅ Melhor legibilidade e reutilização de funções
✅ Proteção de execução com:

```python id="xv2m1f"
if __name__ == "__main__":
    main()
```

---

# 📈 Possíveis Melhorias Futuras

🔹 Persistência de dados com banco de dados
🔹 Interface gráfica
🔹 API REST com FastAPI
🔹 Sistema de autenticação
🔹 Transferências entre contas
🔹 Dockerização do projeto 🐳
🔹 Testes automatizados
🔹 Validação avançada de CPF
🔹 Armazenamento em arquivo JSON ou SQLite

---

# 👨‍💻 Autor

Projeto desenvolvido por Lucas Henrique como prática de estudos durante um bootcamp de Python e Programação Orientada a Objetos.

---

# 📄 Licença

Este projeto está sob a licença MIT.
