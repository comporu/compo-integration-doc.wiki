# Позиции SKU в products.json
Файл с товарами products.json 1С выгружает в папку sync. 
Т.е. относительный путь к файлу будет `sync/products.json`

## Поля файла products.json 
* **goods**: Товары . **Тип**: _Массив объектов_.
* **UID**: Идентификатор товара в 1С. **Тип**: _Строка_.
* **code**: Код товара. **Тип**: _Строка_.
* **name**: Наименование краткое. **Тип**: _Строка_.
* **picture**: имя файла фотографии товара. **Тип**: _Строка_.
* **pictures**: дополнительные фотографии. **Тип**: _Массив строк_.
* **nameFull**: Наименование полное. **Тип**: _Строка_.
* **artikul**: Артикул производителя. **Тип**: _Строка_.
* **price**: РРЦ / МРЦ **Тип**: _Double / Money_.
* **category**: Ключ категории товара. **Тип**: _Строка_. **ключ**: [categories.json](https://github.com/comporu/compo-integration-doc/wiki/categories.json)
* **brand**: Производитель. **Тип**: _Строка_.
* **price_group**: Ценовая группа. **Тип**: _Строка_. **ключ**: [price_groups.json](https://github.com/comporu/compo-integration-doc/wiki/price_groups.json)
* **Unit**: Ед. измерения. **Тип**: _Строка_.
* **params**: Параметры. **Тип**: _Массив объектов_.

## Пример содержимого файла products.json 
```js
{
 "goods": [
  {
   "UID": "b02c38c9-2405-11de-0e99-001fc6c8d47a",
   "code": "08312",
   "name": "Эл. плита Gorenje EC 63399 DX",
   "picture": "b02c38c9-2405-11de-0e99-001fc6c8d47a.jpg",
   "pictures": [
      "b02c38c9-2405-11de-0e99-001fc6c8d47a-1.jpg",
      "b02c38c9-2405-11de-0e99-001fc6c8d47a-2.jpg"
   ]
   "nameFull": "Электрическая плита Gorenje EC 63399 DX",
   "artikul": "EC 63399 DX",
   "price": 22000.00,
   "category": "fc4654ae-ce9d-11e7-9fb1-00155d076d0b",
   "brand": "Gorenje",
   "price_group": "b49127d6-752b-11df-b338-0011955cba6b",
   "Unit": "шт.",
   "params": [
       {"name":"Цвет","value":"Белый", "isfilter": 1, "type": "string" },
       {"name":"Количество конфорок","value":"4", "isfilter": 1, "type": "string"}
     ]
  },
  {
   "UID": "b02c38e6-2405-11de-0e99-001fc6c8d47a",
   "code": "08314",
   "name": "Эл. плита Gorenje EC 65348 DX",
   "picture": "b02c38c9-2405-11de-0e99-001fc6c8d47a.jpg",
   "pictures": [
      "b02c38c9-2405-11de-0e99-001fc6c8d47a-1.jpg",
      "b02c38c9-2405-11de-0e99-001fc6c8d47a-2.jpg"
   ]
   "nameFull": "Электрическая плита Gorenje EC 65348 DX",
   "artikul": "EC 65348 DX",
   "price": 22300.00,
   "category": "fc4654ae-ce9d-11e7-9fb1-00155d076d0b",
   "brand": "Gorenje",
   "price_group": "b49127d6-752b-11df-b338-0011955cba6b",
   "Unit": "шт.",
    "params": [
        {"name":"Цвет","value":"Черный", "isfilter": 1, "type": "string"},
        {"name":"Количество конфорок","value":"3", "isfilter": 1, "type": "string"}
     ]
   }
  ]
}
```