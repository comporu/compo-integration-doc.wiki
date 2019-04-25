# Наличие и остатки
Файл с остатками remains.json 1С выгружает в папку sync. 
Т.е. относительный путь к файлу будет `sync/remains.json`

## Поля файла remains.json 
* **remains**: Остатки . **Тип**: _Массив объектов_.
* **UIDGoods**: Идентификатор товара в 1С. **Тип**: _Строка_. **ключ**: [products.json](https://github.com/comporu/compo-integration-doc/wiki/products.json)
* **UIDWarehouse**: Идентификатор склада в 1С. **Тип**: _Строка_.  **ключ**: [warehouses.json](https://github.com/comporu/compo-integration-doc/wiki/warehouses.json)
* **rest**: Остаток. **Тип**: _Число_.

## Пример содержимого файла products.json 
```js
{
 "remains": [
  {
   "UIDGoods": "d82ff1b3-2427-11de-0e99-001fc6c8d47a",
   "UIDWarehouse": "caff0d1f-54b5-11dc-af34-001a928d5e6b",
   "rest": 2
  },
  {
   "UIDGoods": "d82ff234-2427-11de-0e99-001fc6c8d47a",
   "UIDWarehouse": "7036de5f-6587-11e4-9dfe-00155d076d07",
   "rest": 4
  },
  {
   "UIDGoods": "bfa8e056-242f-11de-0e99-001fc6c8d47a",
   "UIDWarehouse": "caff0d1f-54b5-11dc-af34-001a928d5e6b",
   "rest": 3
  },
  {
   "UIDGoods": "79e1fd48-2806-11de-0e99-001fc6c8d47a",
   "UIDWarehouse": "caff0d1f-54b5-11dc-af34-001a928d5e6b",
   "rest": 10
  }
  ]
}
```