# API ZelaCidade

A API **ZelaCidade** é uma API para registrar e gerenciar problemas urbanos como:

- Buraco 
- Vazamentos
- Lixo
- Iluminação

Ela permite criar, vizualizar, atualizar e deletar ocorrências.
 


## Tecnologias utilizadas:

- Node.js
- Postman
- Express
- Sqlite
- Sqlite3

---

## Instalação

`npm install`


```bash
npm install
```

## Como Executar

```bash
npm run dev
```

Servidor disponivel em: http://localhost3000

---

## Banco de Dados

O banco de dados é criado automaticamente ao iniciar o projeto.

```
database.db
```

### Tabela

| Campo  | Descrição |
|-------|-----------|
|id     | Identificador unico |
|Tipo_Problema | Tipo do problema |
|Localizacao | Onde Ocorreu |
|Descricao | Detalhes do incidente |
|Prioridade| Baixa,media ou alta|
|Nome_solicitante| Quem registrou|
|contato_solicitante| Contato|
|data_registro| Data do registro|
|hora_registro| Hora do registro|
|status_resolucao| Status (Padrão: Pendente)|
|imagem_problema| Url da imagem|


##   Endpoints

### Rota Inicial

```http
GET /
```
Retorna uma pagina HTML simples com informações da API

### Rota para listar todos os incidentes

```http
GET / Incidentes
```
Retorna todos os registros do banco de dados

### Rota para buscar um incidente por ID

```http
GET /incidentes/:id
```

Exemplo:

```
/incidente1
```

### Rota para criar um novo incidente




<!-- ## Esses emojis é um padrão em praticamente TODO README:
## 🚀 Nome da API / Projeto
## 📌 Sobre o Projeto
## 🎯 Objetivo
## 🛠️ Tecnologias
## 📦 Instalação
## ▶️ Como Executar
## ⚙️ Configurações
## 🗄️ Banco de Dados
## 🔗 Endpoints
## 🔐 Segurança
## 📚 Conceitos
## 💡Dicas / Melhorias
## 👩‍💻 Autor
---
## 📖 Descrição
## 🔧 Ferramentas
## 💻 Ambiente
## 📊 Dados
## 🧾 Tabela
## 📡 Requisições
## 📥 Entrada de dados
## 📤 Saída de dados
## 🚫 Bloqueios / proteção
## 🧠 Aprendizado
## 🎓 Educacional
## ⚠️ Atenção
## ❗Importante
## 🤝 Contribuição
## 📄 Licença -->