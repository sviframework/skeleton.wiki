At this point we have an authorised user, and we must to welcome he/she. In this point we must have base controller, who gets the base parameters for template.

We add new abstract Controller class to the controller of BaseBundle, which will be the base for other class in our dependent controllers:

## New Files:
#### Smpl/BaseBundle/Controller/Controller.php
```<?php

namespace Smpl\BaseBundle\Controller;

abstract class Controller extends \Svi\Base\Controller\Controller
{

	protected function getTemplateParameters(array $parameters = [])
	{
		return array_merge($parameters, [
			'guestName' => 'Walery',
		]);
	}

}
```
## Changed Files: 
And now the PromoController class have that implementation:

#### Smpl/PromoBundle/Controller/PromoController.php

```<?php

namespace Smpl\PromoBundle\Controller;

use Smpl\BaseBundle\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;

class PromoController extends Controller
{

	public function indexAction(Request $request)
	{
		return $this->render('index', $this->getTemplateParameters());
	}

}
```