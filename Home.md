Welcome to the bx-usefull wiki!
### Simple d7 debug
```php 
$res_dump = print_r ($event, 1);
Bitrix\Main\Diag\Debug::writeToFile(date('d.m H:i:s')." Log description" . $res_dump, "", "bitrix/log".date('d.m').".txt");
```
### Get users that belongs to different usergroups
```php
$result = \Bitrix\Main\UserGroupTable::getList(array(
    'filter' => array('GROUP_ID'=>17, '!GROUP_ID'=> 28, 'USER.ACTIVE'=>'Y'),
    'select' => array('USER_ID','NAME'=>'USER.NAME','LAST_NAME'=>'USER.LAST_NAME'), 
    'order' => array('USER.ID'=>'DESC'), 
));
$count = 0;
while ($arGroup = $result->fetch()) 
{
	$count++;
}
print_r($count);
```

### Get Iblock Id by Code
```php
function getIBlockIdByCode($sIBlockCode, $bRefreshCache = false)
{
    $obCache = new CPHPCache;
    $iReturnId = 0;
    $CACHE_ID = 'getIBlockIdByCode'.$sIBlockCode.'_______';
    $iCacheTime = 10800; // 3h

    if($obCache->StartDataCache($iCacheTime, $CACHE_ID)):

        if(CModule::IncludeModule('iblock')) {
            $arFilter = array(
                'CODE' => $sIBlockCode,
                'ACTIVE' => 'Y',
                'CHECK_PERMISSIONS' => 'N'
            );
            $dbItems = CIBlock::GetList(array('ID' => 'ASC'), $arFilter, false);
            if($arItem = $dbItems->Fetch()) {
                $iReturnId = intval($arItem['ID']);
            }
        }

        $obCache->EndDataCache($iReturnId);
    else:
        $iReturnId = $obCache->GetVars();
    endif;
    unset($obCache);
    return $iReturnId;
}
```
### Get Section Id by Code
```php
function getSectionIdByCode($sSectionCode,  $bRefreshCache = false)
{
    $obCache = new CPHPCache;
    $iReturnId = 0;
    $CACHE_ID = 'getSectionIdByCode'.$sSectionCode;
    $iCacheTime = 10800; //3 часа

    if($obCache->StartDataCache($iCacheTime, $CACHE_ID)):

        if(CModule::IncludeModule('iblock')) {
            $arFilter = Array('CODE'=>$sSectionCode);
            $db_list = CIBlockSection::GetList(Array(), $arFilter, false,array("ID"));
            if($ar_result = $db_list->GetNext()){
                $iReturnId = $ar_result['ID'];
            }
        }

        $obCache->EndDataCache($iReturnId);
    else:
        $iReturnId = $obCache->GetVars();
    endif;
    unset($obCache);
    return $iReturnId;
}
```

### Get elements count per section
```php
function getElementsCountPerSection($iblockId){
	CModule::IncludeModule("iblock");
	$arFilter = Array('IBLOCK_ID'=>$iblockId, 'GLOBAL_ACTIVE'=>'Y','CNT_ACTIVE'=>true);
	$sectList = CIBlockSection::GetList(Array($by=>$order), $arFilter, true);
	$sections = [];
	while($ar_result = $sectList->GetNext())
	{
		$sections[$ar_result["CODE"]] = ["elements" => $ar_result['ELEMENT_CNT']];
	}
	return ($sections);
}
```
```php
    /**
     * Регистрирует файл в битриксе и отправляет письмо с аттачем
     *
     * @param $emailTemplate
     * @param $arEventFields
     * @param $filename
     */
    public static function SaveAndSend($emailTemplate, $arEventFields, $filename, $siteId = "s1") {
        $fileId = CFile::SaveFile(
            array(
                "name" => "data.txt",
                "tmp_name" => $filename,
                "old_file" => "0",
                "del" => "N",
                "MODULE_ID" => "",
                "description" => "",
            ),
            'mails',
            false,    // ForceMD5
            false     // SkipExt
        );
        // CEvent::SendImmediate($emailTemplate, 's1', $arEventFields, $Duplicate = "N", '', [$fileId]);
		CEvent::Send($emailTemplate, $siteId, $arEventFields, $Duplicate = "N", '', [$fileId]);
        // unlink($filename);
    }
```
### Если сайт упал с ошибкой
Bitrix\Main\DB\SqlQueryException]
Mysql query error: (1271) Illegal mix of collations for operation 'UNION' (400)

SEL ECT NULL AS SITE_ID, NAME, VALUE
FR OM b_option
WHERE MODULE_ID = 'main'
UNION
SEL ECT SITE_ID, NAME, VALUE
FR OM b_option_site
WH ERE MODULE_ID = 'main'
```sql
ALTER TABLE b_option_site CONVERT TO CHARACTER SET utf8 COLLATE utf8_unicode_ci;
```
# Если сайт без https не грузит внешние ресурсы (request has been blocked; the content must be served over HTTPS)
### В dbconn.php
```php
$_SERVER['SERVER_PORT'] = 443;
```
### В settings.php
```php
'https_request' =>
  array(
        "value" => true
  ),
```
