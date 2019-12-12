Welcome to the bx-usefull wiki!
### Simple d7 debug
`$res_dump = print_r ($event, 1);
Bitrix\Main\Diag\Debug::writeToFile(date('d.m H:i:s')."Log description", $res_dump, "bitrix/log".date('d.m').".txt");`
