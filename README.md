# MSK Shop storefront

A Django storefront that connects a multilingual product catalogue to customer accounts, carts and order history.

## Follow an order

1. A shopper opens a product by slug and changes the cart quantity. The [URL configuration](SmartZamovProj/urls.py) maps each action to a view.
2. [Checkout and payment views](SmartZamovApp/views.py) handle order submission, payment redirects and notifications.
3. [Order and OrderItem](SmartZamovApp/models.py) represent a purchase and its line items. Customers can revisit orders from their profile.

The application also includes [account forms](SmartZamovApp/forms.py), [translated fields](SmartZamovApp/translation.py) and [page templates](templates/).

## Development context

This is a source snapshot of the storefront. The [dependency list](requirements.txt) includes Django 5.1, django-modeltranslation and mysqlclient. Local development needs an isolated database, fresh application settings and sandbox integrations. Use synthetic orders for testing and keep credentials, uploaded files and runtime logs outside version control.
