OBS: Existe tradução de todos os Endpoints para `Português brasileiro`, basta configurar no Header: `Accept-Language: pt-BR`.

# Listar Tarefas
* Método: `GET`
* Endpoint: `/tasks`
* Parâmetros de consulta opcionais: `title`, `status`, `page`, `perPage`
## Exemplo de solicitação
```bash
GET /tasks?title=WhateverTitle&status=pending&perPage=15
```
## Exemplo de resposta
```json
{
  "message": "Tasks retrieved",
  "data": {
    "current_page": 1,
    "data": [
      {
        "id": 1,
        "user_id": 1,
        "title": "Task 1",
        "description": "Task description 1",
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

# Obter Tarefa
* Método: `GET`
* Endpoint: `/task/{id}`
## Exemplo de solicitação
```bash
GET /tasks/1
```
## Exemplo de resposta
```json
{
  "message": "Task retrieved",
  "data": {
    "id": 1,
    "user_id": 1,
    "title": "Task 1",
    "description": "Task description 1",
    "status": "pending",
    "created_at": "2023-04-01T12:00:00.000000Z",
    "updated_at": "2023-04-01T12:00:00.000000Z"
  }
}
```

# Criar Tarefa
* Método: `POST`
* Endpoint: `/task`
* Parâmetros obrigatórios: `user_id`, `title`, `description`, `status`
* Restrições: Um usuário não pode ter mais de 3 tarefas pendentes simultaneamente.
## Exemplo de solicitação
```bash
POST /tasks

{
  "user_id": 1,
  "title": "New task",
  "description": "Description of the new task",
  "status": "pending"
}
```
## Exemplo de resposta:
```json
{
  "message": "Task created",
  "data": {
    "id": 2,
    "user_id": 1,
    "title": "New task",
    "description": "Description of the new task",
    "status": "pending",
    "created_at": "2023-04-01T12:00:00.000000Z",
    "updated_at": "2023-04-01T12:00:00.000000Z"
  }
}
```

# Atualizar Tarefa
* Método: `PUT`
* Endpoint: `/task/{id}`
* Parâmetros opcionais: `user_id`, `title`, `description`, `status`
* Restrições: Não é possível alterar o status de "completed" para "pending".
## Exemplo de solicitação
```bash
PUT /tasks/1

{
  "title": "Tarefa atualizada",
  "description": "Descrição da tarefa atualizada",
  "status": "completed"
}
```
## Exemplo de resposta:
```json
{
  "message": "Task updated",
  "data": {
    "id": 1,
    "user_id": 1,
    "title": "Updated task",
    "description": "Updated task description",
    "status": "completed",
    "created_at": "2023-04-01T12:00:00.000000Z",
    "updated_at": "2023-04-01T12:00:00.000000Z"
  }
}
```

# Excluir Tarefa
* Método: `DELETE`
* Endpoint: `/task/{id}`
## Exemplo de solicitação
```bash
DELETE /tasks/1
```
## Exemplo de resposta:
```json
{
  "message": "Task deleted"
}
```