![Back-end](https://cdn-images-1.medium.com/max/2000/1*UyJdADUscDYfk17Z9NqYuA.png)
# Back-end
### [Go Footer](#footer)
- **[1. Install Database or Schema](#1install-database-or-schema)**
- **[2. Cron Job](#2cron-job)**
- **[3. Collection](#3collection)**
	- 3.1 Create Collection
	- 3.2 Using Factory
- **[4. Get Data](#4get-data)**
	- 4.1 From Admin Field

***
## 1.Install Database or Schema
### [Go Header](#back-end)
### **1.1** Create folder Setup 
* **app/code/[Vendor]/[Extention]/Setup**

### **1.2** Insert Data into Database 
  * Create file : **InstallData.php**
  * Create Schema or Insert New Column : **InstallSchema.php**
```php
<?php
namespace Netpower\Ghn\Setup;
use \Magento\Framework\Setup\InstallSchemaInterface;
use \Magento\Framework\Setup\SchemaSetupInterface;
use \Magento\Framework\Setup\ModuleContextInterface;
use \Magento\Framework\DB\Ddl\Table;

class InstallSchema implements InstallSchemaInterface
{

	public function install(SchemaSetupInterface $setup,ModuleContextInterface $context)
	{
		$installer = $setup;
		$installer->startSetup();

		if (!$installer->tableExists('[table_name]')) {
			$table = $installer->getConnection()->newTable(
				$installer->getTable('[table_name]')
			)
				->addColumn(
					'district_id',
					Table::TYPE_INTEGER,
					null,
					[
						'identity' => true,
						'nullable' => false,
						'primary'  => true,
						'unsigned' => true,
					],
					'District ID'
				)->addColumn(
					'name',
					Table::TYPE_TEXT,
					null,
					['nullable' => false],
					'District Name'
				)->addColumn(
					'region_id',
					Table::TYPE_INTEGER,
					null,
					['nullable' => false,
						'unsigned' => true,
					],
					'Region ID'
				)->addColumn(
					'province_id',
					Table::TYPE_INTEGER,
					null,
					['nullable' => false],
					'Province ID'
				)->addColumn(
					'district_number',
					Table::TYPE_INTEGER,
					null,
					['nullable' => false],
					'District Number'
				)->addForeignKey(
      		$installer->getFkName('[table_name]', 'region_id', '[table_name (foreign key) ]', 'region_id'),
      'region_id',
      $installer->getTable('directory_country_region'),
      'region_id',
      Table::ACTION_CASCADE
			);
			$installer->getConnection()->createTable($table);
		}
	}
}
```
* Go into Database. Search **setup_module** then DROP it. 
* Go to Server : **php bin/magento setup:upgrade**

## 2.Cron Job 
### [Go Header](#back-end)
```bash
$ CRON JOB
. _______________________________________________________________________
├── etc
│     └── crontab.xml	
├── Cron
│     └── FileName.php
. ________________________________________________________________________
```
### **2.1** Create \app\code\[Vendor]\[Extention]\etc\crontab.xml
```xml
<?xml version="1.0" ?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Cron:etc/crontab.xsd">
	<group id="default">
		<job instance="[Vendor]\[Extention]\Cron\FileName" method="execute" name="netpower_ghn_cron">
			<schedule>* * * * *</schedule>
		</job>
	</group>
</config>
```

```txt
* * * * * *
| | | | | | 
| | | | | +-- Year              (range: 1900-3000)
| | | | +---- Day of the Week   (range: 1-7, 1 standing for Monday)
| | | +------ Month of the Year (range: 1-12)
| | +-------- Day of the Month  (range: 1-31)
| +---------- Hour              (range: 0-23)
+------------ Minute            (range: 0-59)
```

```txt
* * * * * *                         Each minute


59 23 31 12 5 *                     One minute  before the end of year if the last day of the year is Friday
									
59 23 31 DEC Fri *                  Same as above (different notation)


45 17 7 6 * *                       Every  year, on June 7th at 17:45


45 17 7 6 * 2001,2002               Once a   year, on June 7th at 17:45, if the year is 2001 or  2002


0,15,30,45 0,6,12,18 1,15,31 * 1-5 *  At 00:00, 00:15, 00:30, 00:45, 06:00, 06:15, 06:30,
                                    06:45, 12:00, 12:15, 12:30, 12:45, 18:00, 18:15,
                                    18:30, 18:45, on 1st, 15th or  31st of each  month, but not on weekends


*/15 */6 1,15,31 * 1-5 *            Same as above (different notation)


0 12 * * 1-5 * (0 12 * * Mon-Fri *) At midday on weekdays


* * * 1,3,5,7,9,11 * *              Each minute in January,  March,  May, July, September, and November


1,2,3,5,20-25,30-35,59 23 31 12 * * On the  last day of year, at 23:01, 23:02, 23:03, 23:05,
                                    23:20, 23:21, 23:22, 23:23, 23:24, 23:25, 23:30,
                                    23:31, 23:32, 23:33, 23:34, 23:35, 23:59


0 9 1-7 * 1 *                       First Monday of each month, at 9 a.m.


0 0 1 * * *                         At midnight, on the first day of each month


* 0-11 * * *                        Each minute before midday


* * * 1,2,3 * *                     Each minute in January, February or March


* * * Jan,Feb,Mar * *               Same as above (different notation)


0 0 * * * *                         Daily at midnight


0 0 * * 3 *                         Each Wednesday at midnight
```

### **2.2** Create file Cron : \app\code\[Vendor]\[Extention]\Cron\FileName.php
```php
<?php
namespace [Vendor]\[Extention]\Cron;

class Test 
{
   public function __construct() 
    {}
 
   public function execute()
   {
      //CODE HERE
   }
}
```

### **2.3** Create connect Cron on server : 
```bash
$ crontab -e
```

```txt
#~ MAGENTO START
* * * * * /usr/bin/php /var/www/html/[Source Magento]/bin/magento cron:run | grep -v Ran jobs by schedule >> /var/www/html/[Source Magento]/var/log/magento.cron.log
* * * * * /usr/bin/php /var/www/html/[Source Magento]/update/cron.php >> /var/www/html/[Source Magento]/var/log/update.cron.log
* * * * * /usr/bin/php /var/www/html/[Source Magento]/bin/magento setup:cron:run >> /var/www/html/[Source Magento]/var/log/setup.cron.log
#~ MAGENTO END:

```

### **2.4** Run Crontab
```bash
$ php bin/magento cache:flush
$ php bin/magento cron:run --group="default"

//"default" is group declared in crontab.xml
```

## 3.Collection 
### [Go Header](#back-end)
### **3.1** Create Collection
```bash
$ COLLECTION
. _______________________________________________________________________
├── Model
|     ├── GhnOrder.php 				[1]
|     └── ResourceModel				
|		├── GhnOrder.php		[2]
|		└── GhnOrder 
|			└── Collection.php 	[3]
|
. ________________________________________________________________________
```
* **[1] \app\code\[Vendor]\[Extention]\Model\GhnOrder.php**
```php
<?php
namespace [Vendor]\[Extention]\Model;

use Magento\Framework\Model\AbstractModel;
	
	/**
	 * Collection to get data from directory_country_region
	 */
    class GhnOrder extends AbstractModel
    {   
        protected function _construct()
        {
            $this->_init('[Vendor]\[Extention]\Model\ResourceModel\GhnOrder');
        }
    }
```

* **[2] \app\code\[Vendor]\[Extention]\Model\ResourceModel\GhnOrder.php**
```php
<?php
namespace [Vendor]\[Extention]\Model\ResourceModel;
class GhnOrder extends \Magento\Framework\Model\ResourceModel\Db\AbstractDb
{
    /**
     * Define main table
     */
    protected function _construct()
    {
        $this->_init('sale_ghn_order', 'entity_id');   
	//here "sale_ghn_order" is table name and "entity_id" is the key
    }
}
```

* **[3] \app\code\[Vendor]\[Extention]\Model\ResourceModel\GhnOrder\Collection.php**
```php
<?php

/**
* Ecommerce Resource Collection
*/
namespace [Vendor]\[Extention]\Model\ResourceModel\GhnOrder;

class Collection extends \Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection{
/**
* Resource initialization
*
* @return void
*/
protected function _construct(){
	$this->_init('[Vendor]\[Extention]\Model\GhnOrder', '[Vendor]\[Extention]\Model\ResourceModel\GhnOrder');
	}
}
```

### **3.2** Using Factory 
- **Example**
```php
<?php
namespace Netpower\Ghn\Controller\Adminhtml\System;

use \Magento\Catalog\Model\Product\Visibility;

use Netpower\Ghn\Helper\GhnApi;
use Netpower\Ghn\Model\GetRegionIdFactory;
use Netpower\Ghn\Services\Transport;

use Netpower\Ghn\Services\Config;

class Button extends \Magento\Backend\App\Action
{   
    protected $_ghnApi;
    protected $_getRegionId;
    protected $_log;

    public function __construct(
        \Magento\Backend\App\Action\Context $context,
        GhnApi $ghnApi,
        GetRegionIdFactory $getRegionId,
        Transport $log
         
    ) { 
        $this->_ghnApi = $ghnApi;
        $this->_getRegionId = $getRegionId;
        $this->_log = $log;
        parent::__construct($context);
    }
    public function execute(){

        $token = Config::TOKEN_STAGING;
        $requestToken = array(
            'token' => $token
        );
        
        $requestTokens = json_encode($requestToken);
        $listDistrictProvinceArray = $this->_ghnApi->getDistrictProvince($requestTokens);

	/**********************************************************************
	 *			HERE IS FACTORY
	 **********************************************************************/
        $districts = $this->_getRegionId->create()->getCollection()->getData();

        $this->_log->log($districts);

        }
}
```
- **Get Data**
```php
 $getData = $this->_getRegionId->create()->getCollection()->getData();

```
- **Set Data**
```php
 $setData = $this->_getRegionId->create();
 $setData->setData([name_of_column], $data);
 $setData->save()
```
- **Load Data**
```php
$loadData = $this->_ghnOrder->create()->load(['name_of_column']);
```
- **Update Data** 
```php
//Combine Set and Load Data

$loadData = $this->_ghnOrder->create()->load(['id_of_table']);

$loadData->setData([name_of_column], $data);
$loadData->save()

```
## 4.Get Data 
### [Go Header](#back-end)
### **4.1**. From Admin Field
```php
<?php
namespace Netpower\Ghn\Model;

use \Magento\Store\Model\ScopeInterface;

class Carrier extends AbstractCarrier implements CarrierInterface
{
/**
 * @var string
 */

/**
 * @param \Magento\Framework\App\Config\ScopeConfigInterface $scopeConfig
 * @param \Magento\Quote\Model\Quote\Address\RateResult\ErrorFactory $rateErrorFactory
 * @param \Psr\Log\LoggerInterface $logger
 * @param \Magento\Shipping\Model\Rate\ResultFactory $rateResultFactory
 * @param \Magento\Quote\Model\Quote\Address\RateResult\MethodFactory $rateMethodFactory
 * @param \Netpower\Ghn\Controller\Getdata\Getdata $fee
 * @param array $data
 */
public function __construct(
    ScopeConfigInterface $scopeConfig, 
    array $data = []
)
{
    parent::__construct($scopeConfig, $rateErrorFactory, $logger, $data);
}

/**
 * @return array
 */
public function getAllowedMethods()
{
    /*0*/
    return ['giaohangnhanh' => $this->getConfigData('name') ];
}

/**
 * Processing additional validation to check is carrier applicable.
 *
 * @param \Magento\Framework\DataObject $request
 * @return $this|bool|\Magento\Framework\DataObject
 * @SuppressWarnings(PHPMD.UnusedFormalParameter)
 */
public function processAdditionalValidation(DataObject $request)
{
    /*1*/
    return $this;
}

/**
 * @param RateRequest $request
 * @return bool|Result
 */
public function collectRates(RateRequest $request)
{
    $adminField = $this->_scopeConfig->getValue('[id of section]/[id of group]/[id of field]', ScopeInterface::SCOPE_STORE);
}

```

# Footer
### [Go Header](#back-end)