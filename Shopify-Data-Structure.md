Shopify provides a data model which constrains our options for representing our data in their system.

* Products cannot have sub-Products so there is no way to connect Sermons to Series (when they are both Products)
* Collections display Products based on one or more attributes, but Collections cannot be purchased (though there are optional ways to allow a customer to add all Collection Products to their cart)

If customers could not purchase a Series then we could use Collections to group Sermons and present the Collection to customers. However, because customers can purchase a Series, we have chosen the following representation of our data:

* Series are Products with a Description that lists the Sermons that belong to it
* Sermons are Products with a Description that names the Series the Sermon belongs to

Broadcasts are not Products because they cannot be purchased, but a Broadcast has a relationship to a Product.