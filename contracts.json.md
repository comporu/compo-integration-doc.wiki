# Договоры
Договоры одна из самых важных выгрузок. Договор несет в себе привязки к ценам, холдингам, юр. лицам, складам и другим сущностям.
Но не всегда бывает возможно использовать эту сущность. Иногда компании просто не заводят в базу договоры и работают через понятие юр. лиц. Это не совсем правильно, но тем не менее имеет место быть. В этом случае выгрузка договоров не используется а все условия, цены, привязки к складам навешиваются на юр. лица. 

## contracts.json
Файл с договорами contracts.json 1С выгружает в папку sync. Т.е. относительный путь к файлу будет `sync/contracts.json`



## Поля файла contracts.json 
* **contracts**: Договоры . **Тип**: _Массив объектов_.
* **UID**: Идентификатор записи в 1С. **Тип**: _Строка_.
* **partnerUID**: UID юр. лица. **Тип**: _Строка_. **ключ**: _[contragents.json](https://github.com/comporu/compo-integration-doc/wiki/contragents.json)_
* **customerUID**: UID холдинга. **Тип**: _Строка_. **ключ**: _[customers.json](https://github.com/comporu/compo-integration-doc/wiki/customers.json)_
* **contractNumber**: Бухгалтерский номер договора. **Тип**: _Строка_.
* **contractName**: Наименование договора. **Тип**: _Строка_. 
* **contractDate**: Дата договора **Тип**: _Строка_. 
* **contractTypePriceUID**: Тип цен привязанный к договору **Тип**: _Строка_. **ключ**: _[prices_types.json](https://github.com/comporu/compo-integration-doc/wiki/prices_types.json)_
* **organizationUID**: Организация поставщика. **Тип**: _Строка_. **ключ**: _[organizations.json](https://github.com/comporu/compo-integration-doc/wiki/organizations.json)_


## Пример содержимого файла contracts.json 
```js
{
 "contracts": [
  {
   "UID": "fc4654be-ce9d-11e7-9fb1-00155d076d0b",
   "partnerUID": "c2a49d06-211b-11e4-ac9f-00155d076d07",
   "customerUID": "924b1a81-020e-11e6-ae02-00155d076d07",
   "contractNumber": "9300-К",
   "contractName": "ООО СТОРКЕТ/руб/отсрочка 30 дней",
   "contractDate": "2016-04-14T00:00:00",
   "contractTypePriceUID": "00000000-0000-0000-0000-000000000000",
   "organizationUID": "7c1188c6-5546-11e5-aaa9-00155d076d07"
  },
  {
   "UID": "fc4654bf-ce9d-11e7-9fb1-00155d076d0b",
   "partnerUID": "45038088-2d5a-11e2-b585-00304832d397",
   "customerUID": "f37711fd-fc95-11e5-ae02-00155d076d07",
   "contractNumber": "4460-А ",
   "contractName": "ООО СТОРКЕТ/руб/отсрочка/14",
   "contractDate": "2016-01-18T00:00:00",
   "contractTypePriceUID": "00000000-0000-0000-0000-000000000000",
   "organizationUID": "7c1188c6-5546-11e5-aaa9-00155d076d07"
  }
 ]
}
```
