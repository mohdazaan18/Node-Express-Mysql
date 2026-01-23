## NODEJS-EXPRESS-MYSQL PROJECT

### Requests

| Method | URL                         | Action                                    |
|-------:|-----------------------------|-------------------------------------------|
| GET    | /api/tutorials              | Get all tutorials                         |
| GET    | /api/tutorials/:id          | Get tutorial by ID                        |
| POST   | /api/tutorials              | Add a new tutorial                        |
| PUT    | /api/tutorials/:id          | Update tutorial by ID                     |
| DELETE | /api/tutorials/:id          | Remove tutorial by ID                     |
| DELETE | /api/tutorials              | Remove all tutorials                      |
| GET    | /api/tutorials/published    | Get all published tutorials               |
| GET    | /api/tutorials?title=kw     | Find tutorials by title keyword           |

### Request / Response Format

```json
{
  "title": "My Tutorial",
  "description": "Tutorial description",
  "published": true
}
