# Как работать с рендерами.
Разберем обычную ситуацию: у вас есть рендер используемый в одной таблице, вы хотите его поместить в другую таблицу, но именования полей немного не совпадают, а некоторые поля вообще отсутствуют в RecordSet (вместо них нужно ставить какое-либо определенное значение, например null или false).
Или у вас в одной колонке должны выводиться разные рендеры в зависимости от условий (да еще со всеми вышеперечисленными вариациями). Для решения подобных ситуаций сделан специальный механизм https://gist.github.com/special-k/0b1f723db2e871710e38
Применяется в 2 этапа, сначала формируется специальный реестр рендеров:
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
Затем создадается рендер для конкретного случая:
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