1. Create and set up Domain Services

   a. You can only create one domain services instance per subscription, so it's probably easier to setup a new azure account for testing. To create or set up the service in an existing account, work with the admin of the account.
   
   b. From Azure Portal, "+ Create a resource" -> search "domain services" -> click on "Azure AD Domain Services"
      -> create

   c. On the create page, create a new resource group (or use existing), fill in dns ymacorp.onmicrosoft.com, region us east, sku standard, forest type user. Click next

   d. Networking you can use the default (it creates a new virtual network aadds-vnet)

   f. Click "review+create", then create

   g. It takes a long while to have the DS created, around 40 minutes in my case. And after you're notified the resource is ready, you still need to wait till the "deployment is underway" message disappears from the overview page. And by then it's really ready. The whole process can take about an hour.

2. Create a linux ubuntu vm

   a. If you create the vm in a shared account, please follow guidelines for that account. Pay special attention about the guidelines for networking and security etc. If you can't put the vm in the same virtual network aadds-vnet, one option is to make the virtual network you use a peered network as aadds-vnet. 
   
   b. In my own testing account, I created an VM called ymavm1, ubuntu server 18.04 LTS, in-bound port ssh 22, size Standard_B2s, standard ssd disk, virtual network aadds-vnet, NIC network security group "basic", public inbound ports allow SSH (22), turn off monitoring, 

3. Set up your dev/test environment to use the AAD DS. 

   a. Option 1 is to set up the ubuntu vm so that you can run hpcc from there. 
      In this case, use domain-name:389 as the ldap server address. In my case it's ymacorp.onmicrosoft.com:389

   b. Option 2, which I think is better, is to set up a ssh tunnel between your local desktop/laptop and AAD DS port 389, via the ubuntu vm:
   `
   sudo ssh -L 0.0.0.0:389:aadds-domain-name:389 azureuser@ubuntu-vm-public-ip
   `
   in my case:
`
   sudo ssh -L 0.0.0.0:389:ymacorp.onmicrosoft.com:389 yma@104.45.198.67
`
   With this, you can use localhost:389 as your ldap server address

