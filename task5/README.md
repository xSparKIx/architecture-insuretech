# GraphQL Schema для Client-Info Service

## Задача

Миграция REST API сервиса управления клиентскими данными на GraphQL для решения проблем:

- Высокой вариативности запрашиваемых данных (500+ атрибутов)
- Множества отдельных REST-endpoints для связанных данных
- Увеличения нагрузки из-за N+1 запросов
- Избыточного трафика при передаче полных сущностей

## Решение проблем при использовании GraphQL

| Проблема | Решение GraphQL |
| - | - |
| 500+ атрибутов, разные наборы данных | Клиент сам выбирает нужные поля |
| Множество отдельных ресурсов | Единый endpoint с вложенными типами |
| Увеличивает нагрузку и RPS | 1 запрос вместо N |
| Большой объём передаваемых данных |	Только запрошенные поля|
|||

## Основные сущности

1. Client - основная сущность
2. Document - принадлежат клиенту
3. Relative - связаны с клиентом

## Пример схемы

```graphql
type Query {
  client(id: ID!): Client
  clients(ids: [ID!]): [Client!]!
}

type Client {
  id: ID!
  name: String!
  age: Int
  documents: [Document!]!
  relatives: [Relative!]!
}

type Document {
  id: ID!
  type: String!
  number: String!
  issueDate: String!
  expiryDate: String
}

type Relative {
  id: ID!
  relationType: String!
  name: String!
  age: Int
}
```

## Пример запроса

```graphql
# GraphQL - 1 ЗАПРОС
query GetClientFull($id: ID!) {
  client(id: $id) {
    name
    age
    documents {
      type
      number
    }
    relatives {
      relationType
      name
    }
  }
}

# REST эквивалент - 3 ЗАПРОСА
# 1. GET /clients/{id}          → 200 KB (все 500 полей)
# 2. GET /clients/{id}/documents → 50 KB
# 3. GET /clients/{id}/relatives → 30 KB
# ИТОГО: 280 KB трафика, 3 RPS, высокая латентность
```

## Маппинг REST → GraphQL

|REST Endpoint | GraphQL Query | Преимущество GraphQL|
| - | - | - |
| GET /clients/{id} |	query { client(id: $id) { ... } } |	Запрашиваем только нужные поля |
| GET /clients/{id}/documents |	query { client(id: $id) { documents { ... } } } | Вложенный запрос + фильтрация |
| GET /clients/{id}/relatives | query { client(id: $id) { relatives { ... } } } | Вложенный запрос + фильтрация |
| POST /clients/{id}/documents | mutation { addDocument(...) { ... } } | Возвращаем любые связанные данные |
||||


## Преимущества решения

### Для бизнеса:

- ✅ Снижение нагрузки на сервис (меньше RPS)
- ✅ Ускорение фронтенда (меньше запросов, меньше данных)
- ✅ Гибкость для разных сценариев использования
- ✅ Масштабируемость - легко добавлять новые поля

### Для разработки:

- ✅ Единый endpoint вместо множества REST endpoints
- ✅ Самодокументирующаяся схема (introspection)
- ✅ Безопасность типов на клиенте и сервере
- ✅ Обратная совместимость при добавлении полей

### Для производительности:

- ✅ Снижение трафика в 2-10 раз (только нужные поля)
- ✅ Уменьшение латентности (1 запрос вместо N)
- ✅ Batch-загрузка связанных данных через DataLoader
- ✅ Кэширование на уровне отдельных полей