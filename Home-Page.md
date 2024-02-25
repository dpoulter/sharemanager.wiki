The Home page shows the following sections:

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

