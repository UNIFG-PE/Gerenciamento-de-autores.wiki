# 📖 Documentação - Sistema de Cadastro de Autores

Bem-vindo à documentação oficial do sistema de **Cadastro de Autores**. Aqui você encontrará instruções detalhadas sobre o funcionamento do projeto, organização das classes, banco de dados e guias de uso.

---

## 🔍 Visão Geral

Este sistema permite gerenciar autores em uma interface gráfica Java (Swing), com persistência de dados em MySQL. Foi pensado para ser simples, funcional e educativo para iniciantes.

---

## 📦 Estrutura dos Arquivos

### 1. `Autor.java`
Classe modelo com os atributos:
- `id` (int): identificador do autor.
- `nome` (String): nome do autor.
- `informacoes` (String): informações adicionais.

### 2. `AutorDAO.java`
Classe de acesso ao banco (DAO):
- Conecta ao MySQL.
- Insere novos autores.
- Lista autores ativos.
- Atualiza dados.
- Realiza exclusão lógica (sem apagar do banco).

### 3. `AutorView.java`
Interface gráfica com:
- Campos para nome e informações.
- Botão de cadastro e exclusão.
- Tabela que lista os autores.
- Atualizações em tempo real.

### 4. `Main.java`
Classe que inicia o sistema. Chama a interface `AutorView`.

---

## 🗃️ Banco de Dados

### Script SQL:
```sql
CREATE DATABASE IF NOT EXISTS biblioteca;
USE biblioteca;

DROP TABLE IF EXISTS autores;

CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    informacoes TEXT,
    excluido BOOLEAN DEFAULT FALSE
);
```

### Observações:
- A exclusão é feita com um campo `excluido`.
- Isso permite manter os registros no banco, mas não exibí-los.

---

🧩 Dependências

- Java JDK 11 ou superior
- Conector JDBC MySQL
- MySQL rodando na porta 3307 (ou ajuste conforme necessário)
- IDE Java (Eclipse ou IntelliJ)

---

🚀 Instruções de Uso

1. Clone ou baixe o repositório.
2. Execute o script SQL no seu MySQL.
3. Importe o projeto na sua IDE.
4. Ajuste as credenciais de conexão no 'AutorDAO.java'.
5. Execute 'Main.java' para iniciar o sistema.

---

👨‍💻 Autor

Sistema desenvolvido por [Seu Nome]. Sinta-se livre para contribuir ou adaptar para seu aprendizado.

---

📌 Observações Finais

- Este sistema pode ser expandido para incluir livros, editoras e gêneros.
- Interface visual simples, porém funcional.
- Ótimo para aprendizado de CRUD com Java + MySQL.