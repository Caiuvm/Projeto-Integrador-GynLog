# 🚗 GynLog – Sistema de Controle de Frota

## 📌 Sobre o Projeto

O **GynLog** é um sistema desktop desenvolvido em **Java** com interface gráfica em **Java Swing**, criado com o objetivo de facilitar o **gerenciamento de frotas de veículos**.

O sistema permite o controle completo de veículos, despesas e movimentações, centralizando todas as informações em um único ambiente organizado e intuitivo.

---

## 🎯 Problema que o Projeto Resolve

Muitas empresas ainda realizam o controle de frotas de forma manual, utilizando planilhas desorganizadas ou até anotações em papel.

Isso gera diversos problemas como:

* ❌ Falta de controle sobre o status dos veículos
* ❌ Desorganização das despesas
* ❌ Dificuldade em acessar histórico
* ❌ Perda de tempo e baixa produtividade
* ❌ Decisões baseadas em informações incompletas

---

## 💡 Solução Proposta

O GynLog resolve esses problemas ao:

* ✔️ Centralizar todas as informações em um único sistema
* ✔️ Organizar dados de forma estruturada
* ✔️ Permitir controle em tempo real
* ✔️ Registrar histórico completo de movimentações
* ✔️ Reduzir erros humanos

---

## ⚙️ Funcionalidades

### 🚗 Gestão de Veículos

* Cadastro de veículos
* Atualização de dados
* Controle de status (Ativo, Inativo, Em manutenção)

### 💰 Controle de Despesas

* Registro de despesas por veículo
* Classificação por tipo de despesa
* Armazenamento de valores e datas

### 📊 Movimentações

* Histórico completo de movimentações
* Consulta por veículo
* Registro de operações financeiras

### 📁 Importação e Exportação (Excel)

* Exportação de dados
* Importação de informações
* Geração de relatórios simples

---

## Arquitetura do Projeto

O sistema segue o padrão de separação em camadas:

### 🔹 Model (Entidades)

* Veiculo
* Movimentacao
* TipoDespesa

### 🔹 DAO (Persistência)

* VeiculoDAO
* MovimentacaoDAO

### 🔹 Excel DAO

* VeiculoExcelDAO
* TipoDespesaExcelDAO
* MovimentacaoExcelDAO

### 🔹 View (Interface)

* MainFrame
* TelaVeiculo
* TelaTrocarStatus
* TelaDespesas
* TelaVisualizarDespesas

---

## 🔗 Relacionamentos

* Um **Veículo** pode possuir várias **Movimentações**
* Cada **Movimentação** está associada a:

  * Um veículo
  * Um tipo de despesa

---

## Conceitos Aplicados

* Programação Orientada a Objetos (POO)
* Encapsulamento e abstração
* Padrão DAO (Data Access Object)
* Separação de responsabilidades
* Organização em camadas

---

## Tecnologias Utilizadas

* Java
* Java Swing
* Apache NetBeans

---

## Como Executar o Projeto?

1. Clone o repositório:

```bash
[git clone https://github.com/Caiuvm/Projeto-Integrador-GynLog)
```

2. Abra o projeto no **Apache NetBeans**

3. Execute a classe `Main`

---

## Melhorias Futuras

* Integração com banco de dados (MySQL ou PostgreSQL)
* Sistema de login e autenticação
* Dashboard com gráficos
* Versão web da aplicação
* Relatórios mais avançados

---

## Autores

Desenvolvido por **Caio Vinicius e Davi Martins**

---

## 📄 Licença

Este projeto é de uso acadêmico e educacional.
