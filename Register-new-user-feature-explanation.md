## Register new user feature

The aim of this feature is to add new users into the system such as bill counter person, store room person, manager, and admin. Their roles are as below and yes, most are obvious

### Bill counter person
Should be able to add items to the bill and generate bill.

### Store room person
To update the product info as the new stock arrives

### Manager
To add new users like new bill counter person, store room person, should have the features of store room person and bill counter person as well.

### Admin
The admin is initial user created using database :). His role is to add managers - he has all the functionality of managers as well. Though the admin can do everything, as he has elevated accesses. But the system should run by itself once one manager is created so that technical support is minimized. Yeah, by admin I meant the system admin.

### Misc
Managers can add more managers into the system as well. But currently i am thinking of a way of how the permissions can be revoked, updated, etc. and by whom. I am thinking only the manager who created the user can make changes to the user details like role, etc.. This would lead to managers having a lot of users under her/him whom he can view and update details. And this tree will have admin at the top of all the managers. But if managers create managers, then this tree gets more height-er than 2 which leads to more complexity. Great! 

But of course, I guess, Admins can change anything to anything(as usual).

Wow, I like this complexity and I am still trying to figure this out to a cleaner solution. This situation is similar to a lot of things that I have seen in many real time systems. :)