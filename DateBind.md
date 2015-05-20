# Механизм декларативной подписки на события EventBus

Данный механизм организует работу компонентов с EventBus.

## Использование
Декларативное описание возможно для компонентов SBIS3.**CRM**.TableView, SBIS3.**CRM**.TreeView, SBIS3.**CRM**.CompoundControl. При этом описание должно происходить внутри компонента наследованного от SBIS3.**CRM**.CompoundControl (а не SBIS3.CORE.CompoundControl). Опция **eventBus** должна находиться внутри корневого тэга **component**

### Короткая запись
```
<options name="eventBus">
   <options name="dataBinds" type="array">
      <option>crm:data:someChannelName</option>
   </options>
</options>
```
В данном случае происходит
1. Двусторонняя подписка на события **updated** и **deleted** канала crm:data:someChannelName.
2. При получении событий, в случае, если обновленная/удаленная запись 