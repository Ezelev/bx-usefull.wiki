# Работа с higload-блоками
### Простая выборка с фильтром

```php
\Bitrix\Main\Loader::IncludeModule("highloadblock");

$HLBLOCK_ID = "123";
$hlblock = \Bitrix\Highloadblock\HighloadBlockTable::getById($HLBLOCK_ID)->fetch();
$entity = \Bitrix\Highloadblock\HighloadBlockTable::compileEntity($hlblock);
$entityDataClass = $entity->getDataClass();

$result = $entityDataClass::getList(array(
    "select" => array("*"),
    "order" => array("ID"=>"DESC"),
    "filter" => Array("UF_SOME_FIELD"=>"search text"),

));

while ($arRow = $result->Fetch())
{
    print_r($arRow);
}

```