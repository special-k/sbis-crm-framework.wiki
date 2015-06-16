# Перечень и описание используемых каналов EventBus
## crm:data:contacts
Канал изменений контактов (событий).
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`
параметр `record` не обязательный.

## crm:data:clients
Канал изменений контрагентов.
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`
параметр `record` не обязательный.

## crm:data:leads
Канал изменений лидов.
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`
параметр `record` не обязательный.

## crm:data:fix
Канал изменений закреплений.
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`
параметр `record` не обязательный.