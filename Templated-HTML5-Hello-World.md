Using [prevoius example](Simple-Hello-World) of Hello World we can bulid templated Hello World based on HTML5 and twig.
In this step we must create BaseBundle (it will be really base bundke in our Smpl vednor!).

Now the structure of the code is looks more difficult:

![](http://shibanov.com/files/uploaded_images/201707/screen62343.jpg)

## New Files:

#### Smpl/BaseBundle/Bundle.php
```<?php

namespace Smpl\BaseBundle;

class Bundle extends \Svi\Bundle
{

}
```

#### Smpl/BaseBundle/Views/base.twig

```
<!doctype html>

<html lang="en">
<head>
	<meta charset="utf-8">

	<title>Our sample site on SVI, baby!</title>
	<meta name="description" content="Our Sample Site">
	<meta name="author" content="SVI author">

	<!--[if lt IE 9]>
	<script src="https://cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.3/html5shiv.js"></script>
	<![endif]-->
</head>

<body>

	{% block content %}{% endblock %}

</body>
</html>
```

## Changed Files:

#### app/config/bundles.php

```<?php
	return [
		'Svi\Base\Bundle',
		'Svi\Mail\Bundle',
		'Svi\Crud\Bundle',
		'Svi\File\Bundle',

		'Smpl\BaseBundle\Bundle', // Our BASE bundle, ok <<< WE ADDED THIS BUNDLE!
		'Smpl\PromoBundle\Bundle', // Ads new bundle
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
		return $this->render('index');  // <<<< THIS CALL WAS CHANGED TO USE LOCAL Views/Promo directory
	}

}
```
## New Files:

#### Smpl/PromoBundle/Views/Promo/index.twig

Yes, now we use templates and it's inheritance (read more about twig [there](https://twig.symfony.com/))

```
{% extends 'Smpl/BaseBundle/Views/base.twig' %}

{% block content %}
	Hello, world! Hehe!
{% endblock %}
```

Now we can use bundles and templates!