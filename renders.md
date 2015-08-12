# Как работать с рендерами.
Разберем ситуацию: есть рендер используемый в одной таблице, необходимо применять его в другой таблице. Но именования полей, при этом, не совпадают, а некоторые поля вообще отсутствуют в RecordSet (вместо них нужно ставить какое-либо определенное значение, например null или false, или вычислять значение на основе других полей).<br>
Другая ситуация: в одной колонке должны выводиться разные рендеры в зависимости от условий (плюс все вышеперечисленными вариации так же присутствуют).<br>
Для решения подобных ситуаций создан специальный механизм, который применяется в 2 этапа.
### Первый этап
Сначала формируется реестр рендеров:
```javascript
define('js!SBIS3.CRM.CoolRenderList', ['js!SBIS3.CRM.RenderTools'], function(RenderTools) {
   return {
      renderGenerator: RenderTools.renderGenerator, // <-- инициализация генератора
      renders: {

         render1: function(getter, fieldName, rec) {
            return '[' + getter.get('Ид') + ']';
         },

         render2: function(getter, fieldName, rec) {
            return '{' + getter.get('Ид') + '}';
         },

         render3: function(getter, fieldName, rec) {
            return '*' + getter.get('Ид') + '*';
         }
      }
   }
});
```
### Второй этап
Затем создается рендер для конкретного случая:
```javascript
define('js!SBIS3.CRM.CoolRenderListUsageExample', ['js!SBIS3.CRM.CoolRenderList'], function(renders) {
   return {
      render: renders.renderGenerator({

         render1: {
            condition: function(record) {return record.get('Тип') === 1;}, //Условие для выбора этого рендера
            fieldsAlias: {
               'Ид': 'Имя' //В исходной записи нет поля 'Ид' вместо него будет использовано поле 'Имя'
            }
         },

         render2: {
            condition: function(record) {return record.get('Тип') === 2;}, //Условие для выбора этого рендера
            fieldsValues: {
               'Ид': 'Пусто' //В исходной записи нет поля 'Ид' вместо него будет браться строка 'Пусто'
            }
         },

         render3: {
            condition: function(record) {return record.get('Тип') === 3;}, //Условие для выбора этого рендера
            fieldsValues: {
               'Ид': function(record) {return record.get('МассивЗначений')[8];} //В исходной записи нет поля 'Ид' вместо него будет браться определенный элемент из поля 'МассивЗначений'
            }
         }
      })
   };
});
```
### Применение
```xhtml
<options name="columns" type="array">
   <options>
      ...
      <option name="render" type="function">js!SBIS3.CRM.CoolRenderListUsageExample:render</option>
   </options>
   ...
```

## fieldsAlias
Ассоциативный массив псевдонимов полей.
```javascript
{
   alias1: 'field1',
   alias2: 'field2'
}
```
## fieldsValues
Ассоциативный массив значений полей.
```javascript
{
   alias1: 'value1',
   alias2: function(record) {
      return //возвращаемое значение 
   }
}
```