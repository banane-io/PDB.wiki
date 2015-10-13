# ****Work in progress****

# Usage of CanCan

## Table of content:
*  1. What is CanCan?
*  2. Define the abilities.
*  3. Use the abilities in controllers.
*  4. Use the abilities in views.
*  5. CanCan in the automated tests.

### 1. What is CanCan? 

To make it short, CanCan is a gem that make the process of authorize some content easy. The essential to use CanCan (in our project) is to have a ability model. This model contain the abilities that a user can perform.
In that file we can define certain abilities for certain role. We can also define ability that cannot be perform by specific person or role. 

### 2. Define the abilities.

To define abilities that a user can have we do it in the ability.rb file located in the model folder. In this file you will find the initialize(user) method. One important line we have to understand is "user ||= User.new". 
This line create a new user if the user pass in parameter to the method is null. For example if a user access a page and he's not logged in, a new user will be created to check if he can access the page requested. That new user will never be saved.

Another important line you need to understand is can [action], [model]. This line define an ability of a user. For example if we want to give access to the show action of the player controller we need to add: can :show, Player.
We can also the opposite and don't give access by changing the can to cannot. (cannot :show, Player).

To simplify thing we can specify :all instead of a model and it will give access to the action for all model. We can also use in the action field :manage, it give access to all action for the model. If we want to give access to all
action for all model we could use: can :manage, :all

If we want, we can regroup action into an alias_action. To create an alias we simply put in the beginning of the initialize method: alias_action [action1], [action2], ..., :to => [alias name]. Ex: alias_action :update, :edit, :show, :to => :modify.
We use the alias like a regular action.

We can also give only access to the ressource that the user own. For example we want to give access to the edit method of the player controller but we only want to be able to edit our player not the others. To do that, we can add a verification
when we declaring the ability. 
For example: 

`can :edit, Player do |player|
	user.player_id == player.id
end`

Before giving access to the edit action, we're checking if the user player_id is the player_id requested.

In our project, we have different role and each role have different access. When looking to the ability.rb file, it's pretty easy to understand how to add an access depending of the user role.
For the moment and for testing, our admin role can do everything.

### 3. Use the abilities in controllers.

After you define the ability depending the role, we need to make sure that the controller use our abilities. To do that it's pretty easy, we only add: "authorize_resource" at the beginning of the controller (Refers to existing controller if you're not sure).

### 4. Use the abilities in views.

We can also use the abilities in views. For example, a user with the "normal" role cannot destroy an entity, but an "admin" can. We can add a verification dirrectly in the view to show or hide the link to destroy an entity depending if the user can do the action.
Ex: 

`<? if can? :destroy, entity %>
	[link to destroy an entity]
<% end %>`

We can also replace the can? by cannot? depending of the situation. As you can see we are specifying the entity. We specify it because we could have a verification in the ability.rb file. For example we could authorize the destruction of the entity from anybody if the creation date is 10 days ago.

### 5. CanCan in the automated tests.

When testing the controller of a model that have restriction on some action, we need to have a user with the correct role. To get the correct user we simply use the method: "sign_in users([the role we want])".
Please refers to the users.yml file to see the available users.