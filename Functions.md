# includes/Get_Share_prices.php

//Set exchange
$_SESSION["exchange"]='XLON';
get_historical_prices(date_format($start_date,'Y-m-d'),date_format($end_date,'Y-m-d'));



