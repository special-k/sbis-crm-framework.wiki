# Правила работы с css

## 1. Общий формат именования классов

![Формат именования классов css](https://img-fotki.yandex.ru/get/15534/43145129.2/0_cf170_ae32c546_orig)

### Корневой класс

В корневом элементе компонента должен всегда выставляться css класс.
```
<div class="crm_ModuleName">...</div>
```
### Последующие классы
Классы элементов, находящиеся внутри корневого должны иметь постфикс, описывающие назначение элемента.
```
<div class="crm_ModuleName">
   <div class="crm_ModuleName__someElement">
      ...
   </div>
</div>
```
### Определения и правила
* Класс формата **.crm_ModuleName** называется **корневым** классом модуля.
* Классы формата **.crm_ModuleName** и **.crm_ModuleName__someElement** называются **основными** классами элементов.
* **Каждый элемент должен иметь не более одного основного класса**.

#### Модификаторы
Помимо *основных* классов у элементов могут быть классы-модификаторы.
Формат именования модификаторов:

**.crm_modificatorName**

(имя модификатора в CamelCase регистре с маленькой буквы).
* Допускается любое количество модификаторов наряду с основным классом.
* Исползование модификаторов без основного класса также допускается.

#### Каскадность
* При описании стилистики основных классов каскадность должна **отсутcтвовать**.
* При описании модификаторов должен присутствовать единственный каскад с корневым классом.
* Каскадность может присутствовать при переопределении стилей стандартных классов платформы, при этом, каскад стилей ***ВСЕГДА(!!!)*** должен начинаться с основного класса.
```
.crm_moduleName .ws-someClass {
   /*переопределение стилей*/
}
```

## 2. Оформление css кода
Корневой класс должен быть первым в css файле модуля. Далее располагаются основные классы компонента.

Модификаторы располагаются после основных классов компонента и отделены от них комментарием *"МОДИФИКАТОРЫ"*.
```
.crm_moduleName{
   /*...*/
}
.crm_moduleName__elementName{
   /*...*/
}

/*МОДИФИКАТОРЫ*/

.crm_modificatorName{
   /*...*/
}
```

## 3. Пример
```
<div class="crm_MySuperControl">
   <ul class="crm_MySuperControl__list">
      <li class="crm_MySuperControl__listItem">
         <component data-component="SBIS3.CORE.Button" name="superButton">
            <option name="caption">Супер!</option>
         </component>
      </li>
      <li class="crm_MySuperControl__listItem crm_boldItem">
         Жирный текст
      </li>
   </ul>
</div>
```
Описываем стили:
```
.crm_MySuperControl {
   padding: 8px;
}
/* хорошо */

.crm_MySuperControl__list {
   margin: 8px;
}
/* хорошо */

.crm_MySuperControl .crm_MySuperControl__list {
   margin: 8px;
}
/* плохо */

.ws-button-caption {
   color: red;
}
/* очень плохо! */

.crm_MySuperControl__listItem .ws-button-caption {
   color: red;
}
/* хорошо */

/*МОДИФИКАТОРЫ*/

.crm_MySuperControl .crm_boldItem {
   font-weight: bold;
}
/* хорошо */

.crm_cursiveItem {
   font-style: italic;
}
/* плохо */
```

