# Backend - Cadastro de Usuários (Node.js + MongoDB + Prisma)

Este repositório contém o backend do projeto de cadastro de usuários, desenvolvido com **Node.js**, **Express**, **MongoDB** e **Prisma**.  
Ele é responsável por receber os dados enviados pelo frontend e armazená-los no banco de dados.

---

## 🚀 Tecnologias Utilizadas
- Node.js  
- Express  
- MongoDB  
- Prisma  
- Dotenv  
- Nodemon (desenvolvimento)

---

## 🔧 Configuração do Ambiente

### 1. Instale as dependências:
```bash
npm install
```

### 2. Configure o arquivo `.env`:
```env
DATABASE_URL="mongodb+srv://<usuario>:<senha>@<cluster>/<database>?retryWrites=true&w=majority"
```

### 3. Gere o Prisma Client:
```bash
npx prisma generate
```

### 4. Execute o Servidor em modo desenvolvedor:
```bash
npm run dev
```

---

## ▶️ URL do Servidor
```
http://localhost:3000
```

---

## 📌 Endpoint Principal

### **POST /usuarios**
Endpoint responsável por cadastrar um novo usuário.

#### Corpo esperado:
```json
{
  "nome": "Guilherme",
  "idade": "21",
  "email": "exemplo@email.com"
}
```

#### Resposta:
```json
{
  "message": "Usuário cadastrado com sucesso!"
}
```

---

## 🗄 Banco de Dados

A aplicação utiliza **MongoDB** como banco NoSQL e **Prisma ORM** como camada de acesso para gerenciar a coleção de usuários.

---

## 📜 Licença

Projeto desenvolvido para fins acadêmicos e evolução profissional.  
Sinta-se livre para estudar, reutilizar e modificar.