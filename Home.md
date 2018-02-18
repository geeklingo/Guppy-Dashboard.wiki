# Welcome to the Guppy-Dashboard wiki!
## Setting up the database
To make it simple, install mySQL and import the following SQL file: [GuppyDashboard.sql](https://github.com/geeklingo/Guppy-Dashboard/blob/master/GuppyDashboard.sql)
## Configure the PHP script(s)
### Profit Trailer
Download [pt2msql.php](https://github.com/geeklingo/Guppy-Dashboard/blob/master/pt2msql.php) and make the following changes:  

mySQL database login details: `$con = mysqli_connect("**<DATABASE_IP>**", "**<DB USER>**", "**<PASSWORD>**", "PT_DATA");`  

Path to the PT JSON file: `$PTdb = '/YOUR/PATH/TO/PROFITTRAILER/ProfitTrailerData.json.backup';` 
 
Modify to suit your timezone:  
`$tz = new DateTimeZone('Australia/Brisbane');`  
`date_default_timezone_set('Australia/Brisbane');`
 

### Binance
If you haven't already got an account with [Binance](https://www.binance.com/?ref=13660113), set one up now.

You will need the Binance api installed and configured in order for the script to work. We found this one easy to install and use: https://github.com/jaggedsoft/php-binance-api.

Once you have confirmed that the Binance api is working, download and modify [bin2msql.php](https://github.com/geeklingo/Guppy-Dashboard/blob/master/bin2msql.php):  

mySQL database login details: `$con = mysqli_connect("**<DATABASE_IP>**", "**<DB USER>**", "**<PASSWORD>**", "PT_DATA");`  

Binance API Key: `$BKEY = "**<ENTER-YOUR-BINANCE-API>**";`  

Binance Secret Key: `$BSEC = "**<ENTER-YOUR-BINANCE-SECRET-CODE>**";`  

### Bittrex
Coming soon....  

### Schedule the script run
**Ubuntu**  
Run
`sudo crontab -e`

Add the following to run the script every 10 mins:  
`*/10 *  *  *  * /usr/bin/php /PATH-TO-SCRIPT/.scripts/bin2msql.php`  
`*/10  *  *  *  *  /usr/bin/php /PATH-TO-SCRIPT/.scripts/pt2msql.php`

**CentOS**  
Run
`sudo nano /etc/crontab`

Add the following to run the script every 10 mins:  
` */10 *  *  *  * USERNAME /usr/bin/php /PATH-TO-SCRIPT/.scripts/bin2msql.php`  
 `*/10  *  *  *  * USERNAME /usr/bin/php /PATH-TO-SCRIPT/.scripts/pt2msql.php`  

## Grafana
Before you begin, ensure that you have a [Grafana](https://grafana.com/) instance up and running.

Next add your mySQL data source:
![Configure mySQL data source](https://raw.githubusercontent.com/geeklingo/Guppy-Dashboard/master/Grafana%20mySQL%20Settings.png)
Download and import the [Guppy's Dashboard - GIT Version.json](https://github.com/geeklingo/Guppy-Dashboard/blob/master/Guppy's%20Dashboard%20-%20GIT%20Version.json) template into your Grafana installation.

If you are using the hosted version of Grafana, you will need to enable a remote user on your mySQL server installation. This user should only need SELECT access. Also ensure that your server can be accessed externally.  

If done correctly, this should be the end result:  
![Guppy Dashboard](https://raw.githubusercontent.com/geeklingo/Guppy-Dashboard/master/Guppy%20Dashboard.png)

## Donate
This content is provided free of charge so please don't get scammed into paying 3rd party fees. If you wish to donate to support the ongoing and development to date you may donate to either of the following addresses:
* BTC: 13QHePrFtKPY2axwRLVjEM6AjbbRvDSmP6
* ETH: 0x61a11050DC156CBA3ec49B81FC4F368FBd112059
