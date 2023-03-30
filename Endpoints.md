# A API oferece os seguintes endpoints para gerenciar tarefas:
(OBS: Existe tradução de todos os Endpoints para pt-BR, basta configurar no Header: `Accept-Language: pt-BR`)

## Listar Tarefas
* Método: `GET`
* Endpoint: `/tasks`
* Parâmetros de consulta opcionais: title, status, perPage
### Exemplo de solicitação:
```bash
GET /tasks?title=WhateverTitle&status=pending&perPage=15
```
### Exemplo de resposta:
```json
{
  "message": "Tasks retrieved",
  "data": {
    "current_page": 1,
    "data": [
      {
        "id": 1,
        "user_id": 1,
        "title": "Tarefa 1",
        "description": "Descrição da tarefa 1",
        "status": "pending",
        "created_at": "2023-04-01T12:00:00.000000Z",
        "updated_at": "2023-04-01T12:00:00.000000Z"
      },
      ...
    ],
    "per_page": 15,
    "total": 10
  }
}
```

## Obter Tarefa
* Método: `GET`
* Endpoint: `/task/{id}`
### Exemplo de solicitação:
```bash
GET /tasks/1
```
### Exemplo de resposta:
```json
{
  "message": "Task retrieved",
  "data": {
    "id": 1,
    "user_id": 1,
    "title": "Tarefa 1",
    "description": "Descrição da tarefa 1",
    "status": "pending",
    "created_at": "2023-04-01T12:00:00.000000Z",
    "updated_at": "2023-04-01T12:00:00.000000Z"
  }
}
```

## Criar Tarefa
* Método: `POST`
* Endpoint: `/task`
* Parâmetros obrigatórios: user_id, title, description, status
### Exemplo de solicitação:
```bash
POST /tasks

{
  "user_id": 1,
  "title": "Nova tarefa",
  "description": "Descrição da nova tarefa",
  "status": "pending"
}
```
### Exemplo de resposta:
```json
{
  "message": "Task created",
  "data": {
    "id": 2,
    "user_id": 1,
    "title": "Nova tarefa",
    "description": "Descrição da nova tarefa",
    "status": "pending",
    "created_at": "2023-04-01T12:00:00.000000Z",
    "updated_at": "2023-04-01T12:00:00.000000Z"
  }
}
```
