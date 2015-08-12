# Как работать с рендерами.
Разберем обычную ситуацию: у вас есть рендер используемый в одной таблице, вы хотите его поместить в другую таблицу, но именования полей немного не совпадают, а некоторые поля вообще отсутствуют в RecordSet (вместо них нужно ставить какое-либо определенное значение, например null или false).
Или у вас в одной колонке должны выводиться разные рендеры в зависимости от условий (да еще со всеми вышеперечисленными вариациями). Вы уже приготовились писать суровые условные ветвления, клонировать записи и добавлять поля?)[br]
Мы придумали кое-что по-интереснее.. 
Для красивого решения подобных ситуаций мы написали такую штуку https://gist.github.com/special-k/0b1f723db2e871710e38
Применяется оно в 2 этапа, сначала формируем специальный реестр рендеров, он будет выглядеть примерно так:
```
define('js!SBIS3.CRM.CoolRenderList', ['js!SBIS3.CRM.RenderTools'], function(RenderTools) {
   return {
      renderGenerator: RenderTools.renderGenerator, // <-- применяем наш инструмент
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
А теперь создадим рендер для конкретного случая
```
define('js!SBIS3.CRM.CoolRenderList', ['js!SBIS3.CRM.RenderTools'], function(RenderTools) {
   return {
      renderGenerator: RenderTools.renderGenerator, // <-- применяем наш инструмент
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
Если все, или некоторые рендеры из этого списка надо применить в других условиях, то мы можем написать еще один вариант использования не переписывая сами рендеры.