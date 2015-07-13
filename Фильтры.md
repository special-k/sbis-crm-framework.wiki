## Связка FilterButton - PathFilter - TableView/TreeView/ect...
1. Использовать CRM.FilterButton вместо CORE.FilterButton;
2. Основной фильтр наследовать от CRM.FilterPanel (а не CompoundControl);

Т.о. устраняются проблемы:
* Изменения состояния компонента (т.к. FilterButton больше не использует setValueSelf).
* Обновления данных в фильтре.
* Сохранение установленных фильтров при переключении страницы.