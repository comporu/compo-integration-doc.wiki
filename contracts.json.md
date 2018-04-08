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
* **manager**: Идентификатор менджера который работает с данным договором. **Тип**: _Строка_. **ключ**: _[managers.json](https://github.com/comporu/compo-integration-doc/wiki/managers.json)_
* **regions**: Опциональное поле. Регионы в которых по этому договору может работать клиент. **Тип**: _Массив строк_. **ключи**: _[regions.json](https://github.com/comporu/compo-integration-doc/wiki/regions.json)_   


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
   "organizationUID": "7c1188c6-5546-11e5-aaa9-00155d076d07",
   "manager": "451ccb3e-3e0f-11dc-aef8-a513bc5e7dc2",
   "regions": ["33212-5546-11e5-aaa9-00155d076d07", "3222-5546-11e5-aaa9-00155d076d07"]
  },
  {
   "UID": "fc4654bf-ce9d-11e7-9fb1-00155d076d0b",
   "partnerUID": "45038088-2d5a-11e2-b585-00304832d397",
   "customerUID": "f37711fd-fc95-11e5-ae02-00155d076d07",
   "contractNumber": "4460-А ",
   "contractName": "ООО СТОРКЕТ/руб/отсрочка/14",
   "contractDate": "2016-01-18T00:00:00",
   "contractTypePriceUID": "00000000-0000-0000-0000-000000000000",
   "organizationUID": "7c1188c6-5546-11e5-aaa9-00155d076d07",
   "manager": "451ccb3e-3e0f-11dc-aef8-a513bc5e7dc2",
   "regions": ["33212-5546-11e5-aaa9-00155d076d07", "3222-5546-11e5-aaa9-00155d076d07"]
  }
 ]
}
```

## Поле manager
В некоторых компаниях менеджеры привязаны не к договорам а к клиентам  . В этом случае поле **manager** в этой выгрузке не несет никакой информации и оно будет актуально в выгрузке холдингов - [customers.json](https://github.com/comporu/compo-integration-doc/wiki/customers.json) 

## Поле regions
Если бизнес-процессы отталкиваются от договоров, а не от компаний или юр. лиц, и при этом есть выраженная региональность - то для обеспечения возможности работы только в определенных регионах по определенным договорам - в поле regions необходимо добавлять UIDы регионов.  

В противном случае поле можно оставлять пустым.
Такое же поле присутствует в выгрузке юр. лиц [contragents.json](https://github.com/comporu/compo-integration-doc/wiki/contragents.json) и холдингах - [customers.json](https://github.com/comporu/compo-integration-doc/wiki/customers.json)

Это нужно для обеспечения совместимости с разными типами процессов. Т.е. выбирается какой-то один тип региональности и привязки пользователей к регионам и ключи регионов добавляются в соот.-ю выгрузку. Если Юридические лица привязаны в базе 1С, значит можно добавить это поле в [contragents.json](https://github.com/comporu/compo-integration-doc/wiki/contragents.json) в остальных выгрузках оставить пустым или вообще не выгружать.
