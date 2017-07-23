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
5. You should get next code:



