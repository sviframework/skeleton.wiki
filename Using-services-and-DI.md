In SVI there is built in ability to use services, managers and etc.

Now we try to use new Bundle with service DateTimeSerivice.

## New files:

#### Smpl/DateTimeBundle/Bundle.php:
```<?php

namespace Smpl\DateTimeBundle;

use Smpl\DateTimeBundle\Service\DateTimeService;

class Bundle extends \Svi\Bundle
{

	protected function getServices()
	{
		return [
			'smpl.service.datetime' => 'Service\\DateTimeService',
		];
	}

	/**
	 * @return DateTimeService
	 */
	public function getDateTimeService()
	{
		return $this->getApp()->get('smpl.service.datetime');
	}

}
```

#### Smpl/DateTimeBundle/Service/DateTimeService.php
``` <?php

namespace Smpl\DateTimeBundle\Service;

use Smpl\BaseBundle\ContainerAware;

class DateTimeService extends ContainerAware
{

	public function getCurrentServerTime()
	{
		return date('H:i:s');
	}

}
```

