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

### Формат
```
{recObj: updatingRecord.toObject(),
 areaId: openerParent.getId(),
 areaName: openerParent.getName(),
 areaTemplate: openerParent.getTemplateName()}
```
* onAfterDelete

### Формат
`true`

## CRMDocuments
* onAfterClose

## CRMTheme
* onAddTheme

### Формат
`true`

## navigation