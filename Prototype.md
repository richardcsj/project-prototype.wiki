Project Prototype :  
In this wiki page we are going to present and describe two types of relations in our system :  
**1. User to User relations :**  
It's represented in our property management system by the relations between admin and other type of users (customers and owners). After the registration of any user, his account is unverified by default :  
link to register : /register  
![unverified_account](https://i.imgur.com/H29k3M5.png)  
An unverified account cannot go to menu because we disable this feature for him.  
To make it verified, An admin have to connect and activate the user's account.  
link to login : /login  
Admin account : alice/alice  
then we can activate the account by following the steps :  
Login as Admin **->** Go To Menu **->** Users Management **->** click the button below to activate user  
![activate account](https://i.imgur.com/FTWLbdZ.png)   
If we go back and login with that user now we gonna find it verified and we mention the admin who validated his account :  
![account validated](https://i.imgur.com/ShqwLSc.png)  
Another relation between users is the one relating a customer with owner through the property.  
Owner account : bob/bob
We can see all the clients of a specific owner by following these steps :   
Login as Owner **->** Go To Menu **->** My Clients **->** And we can choose to contact our client
![my client](https://i.imgur.com/dXstuco.png)  
**2. User to domains relations :**   
We have 3 types of relations between user and domains.  
* For Administrator : 
The administrator is the one who manage all domain objects (properties and reviews), he validates the new ones and deletes any domain object if he wants. This is the menu of an admin :  
![admin menu](https://i.imgur.com/ZVoeBmI.png)  
in the property management an admin can activate,deactivate or show details of a property :  
![properties management](https://i.imgur.com/DRUgoI0.png)
same thing in reviews management.  
So all these objects have a field validatedBy that contains the admin who validated the user, review or property.
* For Owner :  
The owner via his menu can manage his properties, display his clients and show the reviews he received for his properties.  
![owner menu](https://i.imgur.com/kfab7aH.png)  
this is an example of the clients view :  
![client contact](https://i.imgur.com/dzj74Pw.png)  
All properties have owner field in order to link the property to the owner.
* For Customer :
The customer have different relations with domain objects. He can search for properties, list them, rent them and cancel rent if he wants.
![customer menu](https://i.imgur.com/AAqAIXV.png)  
Searching can be by type of property.
![search property](https://i.imgur.com/401Vuut.png)  
Once a customer decide to rent a property, a field customer is added to property so we can assure the relation between them.
![searching](https://i.imgur.com/bOqmHvu.png)