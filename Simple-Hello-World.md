In this tutorial we'll make sample Hello World web-application.

So, after install SVI and successful configuring web-server we will got that:

![](http://shibanov.com/files/uploaded_images/201707/hello.svi.local.jpg)

It's a normal behavior becouse there is no some route to process "/" URI. OK. We Just needs to add controller.

What must we do to process "\" route? There are next steps:

1. Create your "Vendor" directory;
2. Create your Bundle directory in your "Vendor" directory;
2. Create Controller directory in yor bundle direcory;
3. Create Bundle php-class in your bundle directory;
4. Implement action in your controller class and override getRoutes method in your bundle class;
5. You should get next files and code:

![](http://shibanov.com/files/uploaded_images/201707/screen123.jpg)

#### app/config/bundles.php

```<?php
	return [
		'Svi\Base\Bundle',
		'Svi\Mail\Bundle',
		'Svi\Crud\Bundle',
		'Svi\File\Bundle',

		'Smpl\PromoBundle\Bundle', // Добавляем новый бандл
	];
```
#### Smpl/PromoBundle/Controller/PromoController.php

```<?php

namespace Smpl\PromoBundle\Controller;

use Svi\Base\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;

class PromoController extends Controller
{

	public function indexAction(Request $request)
	{
		return 'Hello world!';
	}

}
```
#### Smpl/PromoBundle/Bundle.php

```<?php

namespace Smpl\PromoBundle;

class Bundle extends \Svi\Bundle
{

	public function getRoutes()
	{
		return [
			'Promo' => [
				'_front_page' => '/:index',
			],
		];
	}

}
```
File "Smpl/PromoBundle/Bundle.php" is needed in additional description. There is getRoutes method which returns first parts of names of the Controller's names, and declares route names ('_front_page' as example), URI and methods (exclude Action parts of methods names).

So, we maked the simple "Hello world" web-application using SVI.