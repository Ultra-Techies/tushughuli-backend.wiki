# Endpoints

Endpoints are well documented [here](https://github.com/Ultra-Techies/backend/blob/main/endpoints/endpoints.md)


| **No.** | **HTTP** | **Mock Response** |
|---------|----------|-------------------|
| 1       | /signup  | ```json{"username_valid":true,"created":true,"id":1234}```                  |
| 2       | /auth         | ```json{"valid":true,}```                 |
| 3       | /create_task         |```json{"created":true,}```                   |
| 4       | /tasks        |```json[{"id":1,"title":"Pick Trash","description":"remember to pick trash in the backyard","due_date":"7/14/2021","status":"created"}]```    |
| 5       | /update_task         | ```json{"updated":true,}```                  |
| 6       | /delete_user         |```json{"deleted":true,}```                 |
| 7       | /login         |  ```json{"username":"janedoe","email":"janedoe@gmail.com","display_name":"Jane Doe"}```                 |
| 8       | /update_user         | ```json{"updated":true,}```                  |
| 9       | /delete_task         |  ```json{"deleted":true,}```                 |
| 10        |          |                   |
| 11       |          |                   |
