# Механизм декларативной подписки на события EventBus
![Схема работы](https://img-fotki.yandex.ru/get/3008/43145129.2/0_d0e63_8a7d206a_orig)
Механизм позволяет организовать наглядное (для программиста) обновление смежных данных на странице, реализует тонкую настройку оповещений и обработчиков.

Преимущества: 
* повышение скорости разработки,качества кода и, как следствие, качества конечного продукта;
* наглядность для разработчика (сразу видно какие компоненты когда должны обновляться);
* переход от программирования обновления данных к декларативной настройке;

## Использование
Декларативное описание возможно для компонентов
* SBIS3.**CRM**.TableView
* SBIS3.**CRM**.TreeView
* SBIS3.**CRM**.CompoundControl

При этом описание должно происходить внутри компонента наследованного от SBIS3.**CRM**.CompoundControl (а не SBIS3.CORE.CompoundControl). Опция **eventBus** должна находиться внутри корневого тега **component**

Если описывается основной компонент (наследованный от SBIS3.CRM.CompoundControl), то в функции **init** необходимо вызвать метод `SBIS3.CRM.CompoundControl:bindComponent(component, params, recordSet)`, например
```
init: function() {
   moduleClass.superclass.init.call(this);
   if (this._options.eventBus && this._options.eventBus.dataBinds) {
      CompoundControl.bindComponent(this, this._options.eventBus.dataBinds);
   }
},
```
 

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
            <option name="updated">
               <option name="after" type="function">js!SomeModule:someFunctionUpdate</option>
            </option>
            <option name="deleted">
               <option name="after" type="function">js!SomeModule:someFunctionDelete</option>
            </option>
         </options>
         <options name="pub">
            <option name="updated">
               <option name="before" type="function">js!SomeModule:someFunctionBeforePubUpdate</option>
               <option name="after" type="function">js!SomeModule:someFunctionPubUpdate</option>
            </option>
            <option name="deleted">
               <option name="before" type="function">js!SomeModule:someFunctionBeforePubDelete</option>
               <option name="after" type="function">js!SomeModule:someFunctionPubDelete</option>
            </option>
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
<option name="updated">
   <option name="after" type="function">js!SomeModule:someFunctionUpdate</option>
</option>
```
При получении из канала события **updated**, будет вызвана функция _someFunctionUpdate_ из модуля _SomeModule_. В **this** функции будет проброшен компонент внутри которого находится описание **eventBus**.
###### Вариант 2
```
<option name="updated">
   <option name="after">someFunctionUpdate</option>
</option>
```
При получении из канала события **updated**, будет вызвана функция _someFunctionUpdate_ из компонента внутри которого находится описание **eventBus**.
###### Вариант 3
```
<option name="updated">
   <option name="after">true</option>
</option>
```
При получении из канала события **updated**, если обновленная/удаленная запись не находится в recordSet компонента, будет вызываться метод **reload** у компонента внутри которого находится описание **eventBus**.
###### Вариант 4
```
<option name="updated">
   <option name="after">false</option>
</option>
```
При получении из канала события **updated** никакие методы не будут вызываться.