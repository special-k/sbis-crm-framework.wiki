# Перечень и описание используемых каналов EventBus
## crm:data:contacts
Канал изменения контактов (событий).
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`

## crm:data:clients
Канал изменения контрагентов.
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`

## crm:data:leads
Канал изменения лидов.
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`

## crm:data:fix
Канал изменения закреплений.
### События
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`