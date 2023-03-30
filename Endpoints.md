# A API oferece os seguintes endpoints para gerenciar tarefas:
(OBS: Existe tradução de todos os Endpoints para pt-BR, basta configurar no Header: `Accept-Language: pt-BR`)

## Listar Tarefas
* Método: GET
* Endpoint: /tasks
* Parâmetros de consulta opcionais: title, status, perPage

### Exemplo de solicitação:
```bash
GET /api/tasks?title=WhateverTitle&status=pending&perPage=15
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