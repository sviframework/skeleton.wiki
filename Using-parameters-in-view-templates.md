Lets take the [previous sample](Templated-HTML5-Hello-World). Now we need to display "Hello, Walery!" text. But name of our guest we shoul get from the controller parameters. This is very simple. What we must do:

#### Smpl/PromoBundle/Controller/PromoController.php

``` <?php

namespace Smpl\PromoBundle\Controller;

use Svi\Base\Controller\Controller;
use Symfony\Component\HttpFoundation\Request;

class PromoController extends Controller
{

	public function indexAction(Request $request)
	{
		return $this->render('index', [
			'guestName' => 'Wallery',
		]);
	}

}
```

#### Smpl/PromoBundle/Views/Promo/index.twig

``` 
{% extends 'Smpl/BaseBundle/Views/base.twig' %}

{% block content %}
	Hello, {{ guestName }}!
{% endblock %}
```