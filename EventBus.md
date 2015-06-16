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
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`
параметр `record` не обязательный.

## crm:data:leads
Канал изменений лидов.
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`
параметр `record` не обязательный.

## crm:data:fix
Канал изменений закреплений.
* updated
* deleted

### Формат
`{record: <объект $ws.proto.Record>}`
параметр `record` не обязательный.

## CRMFastFilterChannel
* onFilterChange

### Формат
`$.extend({ _eventOwnerId: this.getId() }, filterObj)`

## ContragentCardChannel
* onClose
* onFixation

### Формат
`true`

## CRMContragentChannel
* onFixation

### Формат
`true`

## crm:icon:events
* reload

### Формат
`{eventId: eventId, callId: callId }`

## CRMContacts
* onAfterSave
* onAfterDelete

### Формат
onAfterSave
```
{recObj: updatingRecord.toObject(),
 areaId: openerParent.getId(),
 areaName: openerParent.getName(),
 areaTemplate: openerParent.getTemplateName()}
```
onAfterDelete
`true/false`


### Формат
`true`

## CRMDocuments
* onAfterClose

## CRMTheme
* onAddTheme

### Формат
`true`

## navigation