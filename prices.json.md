# Цены
В данном файле выгружаются посчитанные цены на товары в разрезе типов цен. Это так же стандартный механизм. Бывают случаи когда этого недостаточно и конечные цены, например надо считать на портале. Это выходит за рамки стандартного механизма и необходимый механизм вырабатывается аналитиками.


## prices.json
Файл с типами цен prices.json 1С выгружает в папку sync. Т.е. относительный путь к файлу будет `sync/prices.json`

## Поля файла prices.json 
* **prices**: Цены . **Тип**: _Массив объектов_.
* **UIDGoods**: Идентификатор товара в 1С. **Тип**: _Строка_. **ключ**: [products.json](https://github.com/comporu/compo-integration-doc/wiki/products.json)
* **UIDPricesType**: Идентификатор типа цены в 1С. **Тип**: _Строка_. **ключ**: [prices_types.json](https://github.com/comporu/compo-integration-doc/wiki/prices_types.json)

* **price**: Цена. **Тип**: _Double / Money_.
* **currency**: Валюта. **Тип**: символы. **Длина**: 3. **Стандартные значения**: RUB, EUR, USD


## Пример содержимого файла prices_types.json 
```js
{
 "prices": [
  {
   "UIDGoods": "15877a30-c29e-11dd-b2c1-00304832d396",
   "UIDPricesType": "87a9447d-a59d-11e2-a99c-00304832d397",
   "price": 10655,
   "currency": "RUB"
  },
  {
   "UIDGoods": "773db697-afb3-11e1-b393-00304832d397",
   "UIDPricesType": "87a9447d-a59d-11e2-a99c-00304832d397",
   "price": 6733,
   "currency": "USD"
  },
  {
   "UIDGoods": "84937c36-b5a6-11e4-b708-00155d076d07",
   "UIDPricesType": "87a9447d-a59d-11e2-a99c-00304832d397",
   "price": 19555,
   "currency": "EUR"
  },
  {
   "UIDGoods": "cfde278b-fcd1-11e6-b83a-00155d076d07",
   "UIDPricesType": "87a9447d-a59d-11e2-a99c-00304832d397",
   "price": 35638,
   "currency": "RUB"
  }
 ]
}
```