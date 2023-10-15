# Слой данных

Слой абстрагирует используемую базу данных от бизнес-логики приложения.

## Состав модулей

Представлен модулями, каждый из которых экспортирует сервис, реализующий стандартные CRUD-операции (и дополнительные, при необходимости) над конкретной сущностью: 
* User - сущность пользователя;
* Task - сущность задачи;
* Category - сущность категории;
* Chat - сущность чата;
* BlogPost - сущность поста в блоге;
* Contacts - сущность контактной информации;
* Policy - сущность политики конфиденциальности.

## Общие подходы

Работа с базой данных Mongo ведётся с помощью [ODM Mongoose](https://mongoosejs.com), сопряжение с [Nest.js](https://docs.nestjs.com/techniques/mongodb) обеспечивается пакетом [@nestjs/mongoose](https://www.npmjs.com/package/@nestjs/mongoose)

Для каждой сущности создаются схема и модель документа (а для сущности `Chat` - ещё и схема субдокумента `Message`), в сервисе переопределяются **все** стандартные CRUD-операции, [предоставляемые  Мангустом](https://mongoosejs.com/docs/models.html). Потоки, представления, агрегации и т.п. реализовывать не надо :)

Все методы сервиса возвращают `Promise<POJO>` (POJO - обычный объект Javascript), **не** Mongoose Query и т.п.
Для этого необходимо применять методы запроса Мангуста `.lean()`, `.exec()` и `.toObject()` в конце каждого вызова в одном и следующих сочетаний:

```ts
async crudOp(args) {
  // Вернёт POJO (Plain Old Javascript Object) **без виртуальных полей**
  return Promise.resolve(SomethingModel.crudOp(args).lean().exec())));
}

async crudOp2(args) {
  // Вернёт POJO (Plain Old Javascript Object) **c виртуальными полями**
  return Promise.resolve(SomethingModel.crudOp2(args).exec().toObject())));
}

```

Разница между этими двумя подходами заключается в том, что в первом случае метод запроса Мангуста `.lean()` установит в `true` [одноимённое свойство запроса](https://mongoosejs.com/docs/api/query.html#Query.prototype.lean()), в результате чего при исполнении запроса (с помощью [метода запроса `.exec`](https://mongoosejs.com/docs/api/query.html#Query.prototype.exec())) вернётся не [`Mongoose.Document`](https://mongoosejs.com/docs/api/document.html), а POJO. Но в этом случае "отсекаются" все связанные именно с возможностями `Mongoose.Document`: virtuals (getters,setters) и т.д.
Во втором же случае **сначала** будет выполнен запрос, и вернётся `Mongoose.Document`, и только *потом* он будет преобразован к POJO с помощью метода [`.toObject()`](https://mongoosejs.com/docs/api/document.html#Document.prototype.toObject()).

Таким образом, первый подход является более производительным, но связан с потерей всех дополнительных возможностей, когда второй метод работает потенциально чуть дольше, но позволяет сохранить больше информации. Выбор подхода зависит от наличия виртуальных свойств в модели.

Все возвращаемые объекты передачи данных типизируются.
Типы для DTO именуются по схеме `<Data-content>DataDTO` в CamelCase (например `CategoryDataDTO`, `TasksDataDTO` и т.п.), типизация хранится в соответствующих файлах в `src/common/types`.

Готовые модули размещаются в `src/datalake`. Модули этого слоя *не предполагают* наличия контроллера/гейтвея.

## Схема модели данных приложения

![Модель данных приложения](https://kspshnik.com/pub/img/Database_model-V2.drawio.png)

