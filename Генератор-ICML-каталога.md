## Общие сведения
* После установки модуля настройки генерации icml каталога можно найти в разделе Магазин > Настройки > Экспорт данных.
* Xml файл каталога и файл логов сохраняется в `/bitrix/catalog_export`
* Логику экспорта запускает `/bitrix/php_interface/retailcrm/export_run.php`
* Формат файла, согласно которому генерируется icml описан в [https://docs.retailcrm.ru/Developers/modules/ICML](документации)

## Последовательность работы генератора
1. первым запускается файл export_run из `/bitrix/php_interface/retailcrm/export_run.php` 
   он собирает объект XmlSetup и отправляет в RetailCrmXml
2. RetailCrmXml управляет работой двух классов:
* IcmlDataManager - собирает данные для записи в icml.
* IcmlWriter - записывает данные в icml (запись происходит через модуль php [XMLWriter](https://www.php.net/manual/ru/book.xmlwriter.php))