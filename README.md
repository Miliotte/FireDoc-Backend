# 🔥 FireDoc: Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)

API de **Gerenciamento Eletrônico de Documentos (GED)**. Fork de [Cassio-Oliveira/FireDoc-Backend](https://github.com/Cassio-Oliveira/FireDoc-Backend). Esta é a base do backend, com as rotas de documentos e usuários já definidas e respostas de exemplo.

## 🛣️ Rotas

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/create-document` | Cria um documento |
| `GET` | `/list-document` | Lista os documentos |
| `DELETE` | `/delete-document` | Remove um documento |
| `POST` | `/create-user` | Cria um usuário |
| `GET` | `/list-user` | Lista os usuários |
| `DELETE` | `/delete-user` | Remove um usuário |

## ▶️ Como executar

Precisa do [Node.js](https://nodejs.org/) 20 ou superior.

```bash
git clone https://github.com/Miliotte/FireDoc-Backend.git
cd FireDoc-Backend
npm install
npm start
```

A API sobe em `http://localhost:3333`.

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
