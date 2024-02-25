``The Home page shows the following sections:

* Momentum Top 10
* Quality Top 10
* Value Top 10
* Overall Top 10
* System Messages

The Home page is executed on page _public/index.php_

### index.php 
The following code will get the stats:

`$momentum_topten = get_momentum_topten(); `

`$value_topten = get_value_topten(); `

`$quality_topten = get_quality_topten(); `

`$overall_topten = get_overall_topten(); `

`$last_update = get_last_update();`


The page is then redered with the following page:

`render("quote_form.php", ["title" => "Stock Quote","momentum_topten"=> $momentum_topten,"value_topten"=> $value_topten,"quality_topten"=> $quality_topten,"overall_topten"=> $overall_topten,"last_update"=> $last_update]);
`

### get_momentum_topten()

* Function part of: includes/share_functions.php

* Code logic:


`function get_momentum_topten(){`

	`//Get statistics job date`

	`$rows=query("select date(date_sub(max(job_date),INTERVAL 0 DAY)) job_date from jobs where job_name='get_statistics'");`

	`$job_date=$rows[0]['job_date'];`

	`//Get top ten `

	`$rows=query("select ss.symbol, ss.name, s.value from statistics s, stock_symbols ss where s.symbol=ss.symbol and indicator='momentum_score' and date=? and ss.exchange=? order by value DESC limit 10",$job_date,$_SESSION["exchange"]);`

	`return $rows;`
`}`





