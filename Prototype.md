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
**2. User to domain relations :**   

