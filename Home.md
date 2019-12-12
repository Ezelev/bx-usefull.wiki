Welcome to the bx-usefull wiki!
### Simple d7 debug
```php 
$res_dump = print_r ($event, 1);
Bitrix\Main\Diag\Debug::writeToFile(date('d.m H:i:s')." Log description" . $res_dump, "", "bitrix/log".date('d.m').".txt");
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