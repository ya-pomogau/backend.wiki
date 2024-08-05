
# Описание сущностей, модулей и взаимосвязей проекта

Бэкенд строится по многослойной архитектуре. Выделяем следующие слои:

* [datalake](https://github.com/ya-pomogau/backend/wiki/datalake-layer) - слой абстрагирования от типа, вида и физической структуры БД
* features - слой бизнес-логики проекта
* api - слой обслуживания потребностей фронтенда проекта.

## Тестовые юзеры

[ya-pomogau-db.users.json](https://github.com/user-attachments/files/16496151/ya-pomogau-db.users.json)

### Создать юзеров в контейнере

```shell
docker exec -it <mongo-container-name> mongosh

use <your-db-name/default: i-help-db>

# Admin user
db.users.insertOne(
{
permissions: ['CONFIRM_USER', 'RESOLVE_CONFILICT', 'SET_CATEGORY_POINTS'],
login: 'admin4',
password: '$2b$10$IrIjjlvjQLd6fIP4CYs.ge3GuAtgK1lw1Ly0IhodviI2yNkg9uVA6',
vkID: null,
isRoot: true,
isActive: true,
address: 'some address',
avatar: 'https://kspshnik.com/pub/img/brienzersee_pre.jpg',
name: 'admin4',
phone: '+78776637383',
vkId: '8741385541016382000',
role: 'Admin'
});
```
### Залогиниться за Админа

Роут `/login`
username: `admin4`
password: `0987654321`

Ура, вы рут Админ, можете делать, что хотите

![image](https://github.com/user-attachments/assets/2eb1b8c3-6641-4d3e-8802-c22a4ad4ea2e)

### Залогиниться за Волантёра / Реципиента

Роут `/profile`

Войти через ВК

По умолчанию в базе создаётся юзер с ролью Волантёр.

Чтобы изменить роль на Реципиента удобно сделать это через консоль в базе

```shell
docker exec -it <mongo-container-name> mongosh

use <your-db-name/default: i-help-db>

db.users.find(); // покажет юзеров, найти vkId нужного Волонтёра
db.users.updateOne({vkId: '<Your vkId>'}, {$set: {role: 'Recipient'}});
```
После этого логаут на фронте, заново логин через ВК. Поздравляю, вы стали Ресипиентом.