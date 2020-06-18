1. Create and set up Domain Services

   a. You can only create one domain services instance per subscription, so it's probably easier to setup a new azure account for testing. To create or set up the service in an existing account, work with the admin of the account.
   
   b. From Azure Portal, "+ Create a resource" -> search "domain services" -> click on "Azure AD Domain Services"
      -> create

   c. On the create page, create a new resource group (or use existing), fill in dns ymacorp.onmicrosoft.com, region us east, sku standard, forest type user. Click next

   d. Networking you can use the default (it creates a new virtual network aadds-vnet)

   f. Click "review+create", then create

   g. It takes a long while to have the DS created, around 40 minutes in my case. And after you're notified the resource is ready, you still need to wait till the "deployment is underway" message disappears from the overview page. And by then it's really ready. The whole process can take about an hour.


