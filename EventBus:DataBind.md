# Механизм декларативной подписки на события EventBus
![Схема работы](https://img-fotki.yandex.ru/get/5414/43145129.2/0_d0f30_ccf822a_orig)
Механизм позволяет организовать наглядное (для программиста) обновление _смежных_ данных на странице, реализует тонкую настройку распространения оповещений и привязки обработчиков.

Преимущества: 
* _повышение_ скорости разработки, качества кода и, как следствие, **качества конечного продукта**;
* наглядность взаимосвязи компонентов;
* переход от программирования к настройке;
* автоматическая поддержка серверных событий.

## Использование
Декларативное описание возможно для компонентов:
1. c методом **getRecordSet**, возвращающий **$ws.proto.RecordSet**;
2. c методами **getDataSource** и **getItems**;
3. через **SBIS3.CRM.Data.SbisService**.

При этом описание должно происходить внутри компонента, включающего миксин SBIS3.CRM.DataBindMixin (либо наследованного от SBIS3.**CRM**.CompoundControl). Опция **eventBus** должна находиться внутри корневого тега **component**

### Короткая запись
```
<options name="eventBus">
   <options name="dataBinds" type="array">
      <option>crm:data:someChannelName</option>
   </options>
</options>
```
В данном случае происходит

1. Подписка на события **updated** и **deleted** канала _crm:data:someChannelName_.
1. При получении событий, если обновленная/удаленная запись не находится в recordSet компонента, будет вызываться метод **reload** у компонента.
1. Подписка на события **onRecordUpdated** и **onRecordDeleted** recordSet компонента.
1. Вызов событий **updated** и **deleted** в канале _crm:data:someChannelName_ при соответствующих событиях в recordSet.

Возможна одновременная подписка на несколько каналов
```
<options name="eventBus">
   <options name="dataBinds" type="array">
      <option>crm:data:someChannelName1</option>
      <option>crm:data:someChannelName2</option>
      <option>crm:data:someChannelName3</option>
   </options>
</options>
```

### Полная запись
```
<options name="eventBus">
   <option name="concurrency">true</option>
   <option name="concurrencyTimeout">5</option>
   <options name="dataBinds" type="array">
      <options>
         <option name="channel">crm:data:contacts</option>
         <options name="sub">
            <options name="updated">
               <option name="after" type="function">js!SomeModule:someFunctionUpdate</option>
            </options>
            <options name="deleted">
               <option name="after" type="function">js!SomeModule:someFunctionDelete</option>
            </options>
         </options>
         <options name="pub">
            <options name="updated">
               <option name="before" type="function">js!SomeModule:someFunctionBeforePubUpdate</option>
               <option name="after" type="function">js!SomeModule:someFunctionPubUpdate</option>
            </options>
            <options name="deleted">
               <option name="before" type="function">js!SomeModule:someFunctionBeforePubDelete</option>
               <option name="after" type="function">js!SomeModule:someFunctionPubDelete</option>
            </options>
         </options>
      </options>
   </options>
</options>
```
#### Опции

##### channel
Название канала через который происходит передача событий.
##### sub
Раздел декларативного описания подписки на события канала, содержит внутри себя массив декларативных описаний действия по каждому событию (в настоящий момент доступны только события **updated** и **deleted**).
##### pub
Раздел декларативного описания публикации событий в канал, содержит внутри себя массив декларативных описаний действия по каждому событию (в настоящий момент доступны только события **updated** и **deleted**, которые будут отправляться при событиях **onRecordUpdated** и **onRecordDeleted** recordSet компонента).
##### concurrency
Вызов только первого обработчика при подписке на несколько каналов и одновременных событиях из нескольких каналов.
##### concurrencyTimeout
Время в рамках которого срабатывания событий считается одновременным (в миллисекундах).
#### События и действия
Внутри описания раздела подписки **sub** доступны события **updated** и **deleted** и действие **after**.

Внутри описания раздела публикации событий **pub** доступны события **updated** и **deleted**; действия **before** и **after**. Вызов **setResult**(false) в обработчике на действие **before** предотвратит распространения события (и вызов обработчика на действие **after**).
##### Описание событий
###### Вариант 1
```
<options name="updated">
   <option name="after" type="function">js!SomeModule:someFunctionUpdate</option>
</options>
```
При получении из канала события **updated**, будет вызвана функция _someFunctionUpdate_ из модуля _SomeModule_. В **this** функции будет проброшен компонент внутри которого находится описание **eventBus**.
###### Вариант 2
```
<options name="updated">
   <option name="after">someFunctionUpdate</option>
</options>
```
При получении из канала события **updated**, будет вызвана функция _someFunctionUpdate_ из компонента внутри которого находится описание **eventBus**.
###### Вариант 3
```
<options name="updated">
   <option name="after">true</option>
</options>
```
При получении из канала события **updated**, если обновленная/удаленная запись не находится в recordSet компонента, будет вызываться метод **reload** у компонента внутри которого находится описание **eventBus**.
###### Вариант 4
```
<options name="updated">
   <option name="after">false</option>
</options>
```
При получении из канала события **updated** никакие методы не будут вызываться.

## Полезные методы

### bindComponent

Можно описывать прикладные компоненты-контейнеры, вызвая метод `SBIS3.CRM.DataBindModule:bindComponent(component, dataBinds, concurrency, recordSet)` в init, например
```
init: function() {
   moduleClass.superclass.init.call(this);
   if (this._options.eventBus && this._options.eventBus.dataBinds) {
      CompoundControl.bindComponent(this, this._options.eventBus.dataBinds, true, this._recordSet);
   }
},
```