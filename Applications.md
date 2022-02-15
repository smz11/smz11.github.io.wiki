## TM1 Applications / Приложения TM1 Web
   
 Шаги и действия при нативном создании приложений ТМ1 Web 
     
**Вариант использования:** для того, чтобы почистить папку }externals.
 1. Создание приложения путем опубликования из Microsoft Excel Add-in
 2. Создание приложения путем публикации Cube View
     
**Примечание:**
 * Приложение может быть опубликовано как частное, или как публичное. 
 * Доступ к приложениям может быть ограничен требованиями безопасности.
## Цепочка действий
  
|Действие|Объект|Тип|Действие подробно|Последствия|
  |---|:-:|:-:|:-:|---|
  |`Создание`|[`Cube view`](https://www.ibm.com/docs/ru/cognos-tm1/10.2.2?topic=SS9RXT_10.2.2/com.ibm.swg.ba.cognos.tm1_ug.10.2.2.doc/t_creatinganewcubeview_n1209d4.html#CreatingaNewCubeView_N1209D4)|`частный`|Открыли куб для просмотра в `Architect`, сохранили private Cube view|`cube1.Form-1.admin.blb`, `data\NAMESPACE\User\cube1}vues\Form-1.vue`|
  |`Публикация`|[`Cube view`](https://www.ibm.com/docs/ru/cognos-tm1/10.2.2?topic=SS9RXT_10.2.2/com.ibm.swg.ba.cognos.tm1_ug.10.2.2.doc/t_creatinganewcubeview_n1209d4.html#CreatingaNewCubeView_N1209D4)|`частный`|в `Architect` перетаскиванием в папку Приложения|`Form-1.view`|
  |`Публикация`|[`Cube view`](https://www.ibm.com/docs/ru/cognos-tm1/10.2.2?topic=SS9RXT_10.2.2/com.ibm.swg.ba.cognos.tm1_ug.10.2.2.doc/t_creatinganewcubeview_n1209d4.html#CreatingaNewCubeView_N1209D4)|`публичный`|в `Architect`, куб->представления, `Публиковать`|файл `Form-1.vue` перемещается из `data\NAMESPACE\User\cube1}vues` в `data\cube1}vues`|
  |`Удаление`|[`Cube view`](https://www.ibm.com/docs/ru/cognos-tm1/10.2.2?topic=SS9RXT_10.2.2/com.ibm.swg.ba.cognos.tm1_ug.10.2.2.doc/t_creatinganewcubeview_n1209d4.html#CreatingaNewCubeView_N1209D4)|`частный`|в `Architect`, Приложения|т.к. частная вьюха опубликованная ранее стала неактуальной|
  |`Публикация`|[`Cube view`](https://www.ibm.com/docs/ru/cognos-tm1/10.2.2?topic=SS9RXT_10.2.2/com.ibm.swg.ba.cognos.tm1_ug.10.2.2.doc/t_creatinganewcubeview_n1209d4.html#CreatingaNewCubeView_N1209D4)|`публичный`|в `Architect` перетаскиванием в папку Приложения|`Form-1.view`|
  |`Публикация`|[`Cube view`](https://www.ibm.com/docs/ru/cognos-tm1/10.2.2?topic=SS9RXT_10.2.2/com.ibm.swg.ba.cognos.tm1_ug.10.2.2.doc/t_creatinganewcubeview_n1209d4.html#CreatingaNewCubeView_N1209D4)|`публичный`|в `Architect`, куб->представления, `Публиковать`|файл `Form-1.vue` перемещается из `data\NAMESPACE\User\cube1}vues` в `data\cube1}vues`|


* `\data\cube1.Form-1.admin.blb`
```
<?xml version="1.0" encoding="utf-8"?><ViewProperties><RowDimensions></RowDimensions></ViewProperties>
```
* `\data\NAMESPACE\User\cube1}vues\Form-1.vue`
```
Данные
```
* `\data\}applications\Формы\}NAMESPACE\User\Form-1.view`
```
FILE_FORMAT=100
ENTRYNAME=Form-1
ENTRYTYPE=view
ENTRYREFERENCE=TM1:///VIEW/PRIVATE/cube1/Form-1
REMOVEBLOBONDELETE=No
```
* `\data\}applications\Формы\}NAMESPACE\User\Form-1.view`
````
FILE_FORMAT=100
ENTRYNAME=Form-1
ENTRYTYPE=view
ENTRYREFERENCE=TM1:///VIEW/PUBLIC/cube1/Form-1
REMOVEBLOBONDELETE=No
```
