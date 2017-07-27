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
#### Smpl/BaseBundle/Container.php
``` <?php

namespace Smpl\BaseBundle;

class Container extends \Svi\Base\Container
{

	/**
	 * @return \Smpl\DateTimeBundle\Bundle
	 */
	public function getDateTimeBundle()
	{
		return $this->getApp()->get('bundle.smpldatetime');
	}

}
```
#### Smpl/BaseBundle/ContainerAware.php
``` <?php

namespace Smpl\BaseBundle;

class ContainerAware extends \Svi\Base\ContainerAware
{
	/** @var Container */
	protected $c;

	public function __construct(\Svi\Application $app)
	{
		$this->c = Container::getInstance($app);
		/**
		 * In this place we have the right to use Singletone becouse Container do not must implements some logic,
		 * but it must declare the methods, which we can use to get access to Bundles. So if we need use this Container
		 * in other instance of application or other class, we need to declare new Container class, which will realize
		 * methods to get access of something new Bundles what we needs.
		 *
		 * Calling of the base __construct is not required, bun can be called if task require it
		 */
	}

}
```
#### Smpl/BaseBundle/Container.php
``` <?php

namespace Smpl\BaseBundle;

class Container extends \Svi\Base\Container
{

	/**
	 * @return \Smpl\DateTimeBundle\Bundle
	 */
	public function getDateTimeBundle()
	{
		return $this->getApp()->get('bundle.smpldatetime');
	}

}
```

## Changed Files

#### app/config/bundles.php
``` <?php
	return [
		'Svi\Base\Bundle',
		'Svi\Mail\Bundle',
		'Svi\Crud\Bundle',
		'Svi\File\Bundle',

		'Smpl\BaseBundle\Bundle', // Our BASE bundle, ok
		'Smpl\PromoBundle\Bundle', // Ads new bundle
		'Smpl\DateTimeBundle\Bundle', // DateTimeBundle
	];
```

#### Smpl/BaseBundle/Controller/Controller.php
```<?php

namespace Smpl\BaseBundle\Controller;

use Smpl\BaseBundle\Container;
use Svi\Application;

abstract class Controller extends \Svi\Base\Controller\Controller
{
	/** @var Container */
	protected $c;

	public function __construct(Application $app)
	{
		$this->c = Container::getInstance($app);
		/**
		 * In this place we have the right to use Singletone becouse Container do not must implements some logic,
		 * but it must declare the methods, which we can use to get access to Bundles. So if we need use this Container
		 * in other instance of application or other class, we need to declare new Container class, which will implement
		 * methods to get access of something new Bundles what we needs.
		 *
		 * Calling of the base __construct is not required, bun can be called if task require it
		 */
	}

	protected function getTemplateParameters(array $parameters = [])
	{
		return array_merge($parameters, [
			'guestName' => 'Walery',
		]);
	}

}
```
#### Smpl/PromoBundle/Controller/PromoController.php
```<?php

namespace Smpl\PromoBundle\Controller;

use Smpl\BaseBundle\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;

class PromoController extends Controller
{

	public function indexAction(Request $request)
	{
		return $this->render('index', $this->getTemplateParameters([
			'time' => $this->c->getDateTimeBundle()->getDateTimeService()->getCurrentServerTime(),
		]));
	}

}
```
#### Smpl/PromoBundle/Views/Promo/index.twig
```
{% extends 'Smpl/BaseBundle/Views/base.twig' %}

{% block content %}
	Hello, {{ guestName }}! Time is {{ time }}
{% endblock %}
```

Now we get some like this: "Hello, Walery! Time is 22:05:05"
