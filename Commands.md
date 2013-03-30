# Commands
## User Commands
**/cpublic** - _Creates a public protection._<br />
Alias of: **/lwc -create public** or **/lwc -c public**<br />
Anyone can use a Public protection, but no one can protect it.<br />

**/cpassword** - _Password-protect a block._<br />
Alias of: **/lwc -create password** or _/lwc -c password_<br />
Each time you login you need to enter the password to access it. (if someone else knows the password, they can access it too.)<br />

**/cprivate** - _Create a private protection._<br />
Alias of: **/lwc -create private** or **/lwc -c private**<br />
Private means private: you can also allow other users or groups to access the block as well. This is done by adding them after "private". You can add more than one group and/or user per command.<br />
When you prefix a User or Group with an '@', this User/Group will be able to modify the block and add other users. They cannot disable the owner from modifying it.<br />

Example:<br />
/lwc -c private Username g:Groupname @username2<br />
/cprivate Username g:Groupname @Usernam2<br />

**/cmodify** - _Modify an existing protection, adding or removing users and/or groups._<br />
Alias of **/lwc -modify** or **/lwc -m**<br />
See /lwc create, the example for private protections. The same syntax is used for this command.<br />
There's an additional prefix however. Writing a '-' infront of a User or Group removes the access from the block.<br />

Example:<br />
/lwc -m -g:Members -> This removes access to the chest for all Members.<br />
/cmodify -User1 @someguy -> this removes access to the block for User1 and gives SomeGuy admin privileges.<br />
/cmodify town:SomeTown -> this grants access to the block for all members of SomeTown. (note: Tested with Towny)

**/cunlock**' - _Unlock a password-protected block._<br />
Alias of: **/lwc -unlock** or **/lwc -u**<br />

**/cinfo** - _Punch a protection to view information on it._<br />
Alias of **/lwc -info** or **/lwc -i**<br />

**/cremove**<br />
Alias of **/lwc -remove** or **/lwc -r**<br />

**/climits** - _View the amount of protections you are allowed._<br />
Alias of **/lwc -info limits** or **/lwc -i limits**<br />

**/lwc mode**<br />
Persistent mode will let you perform your last command on multiple blocks, untill you turn it off.<br />
**/lwc mode persist on** - _turns on persist mode._<br />
**/lwc mode persist off** - _turns off persist mode._<br />
droptransfer mode makes dropped items automatically go to a designated chest.<br />
**/lwc mode droptransfer select** - _Select the chest drops go to._<br />
**/lwc mode droptransfer on** - _Enable the droptransfer._<br />
**/lwc mode droptransfer off** - _Disable the droptransfer._<br />
**/lwc mode droptransfer status** - _Display the status of the droptransfer._<br />

**/lwc flag**<br />
Usable flags:<br />
Redstone: If "on", redstone can open doors.<br />
Alias : **/credstone on** or **/credstone off**<br />
Example : /lwc flag Redstone on<br />


**/lwc menu**<br />
The basic version of the menu displays basic commands like /cprivate and /cinfo. The advanced version lets you see more info and detailed commands.<br />

## Admin Commands
**/lwc admin view** - _View a protected inventory as if you were standing beside it using the protection's id._<br />
**/lwc admin find** - _View all protections created by a player._<br />
**/lwc admin foreceowner** - _Change the owner of a protection._<br />
**/lwc admin remove** - _Remove a protection by using its id._<br />
**/lwc admin purge** - _Remove all protections by a player._<br />
**/lwc admin cleanup** - _Attempt to cleanup the database._<br />
**/lwc admin version** - _View the loaded LWC version and the latest available._<br />
**/lwc admin update** - _Update to the latest version of LWC._<br />
**/lwc admin report** - _View the LWC performance report._<br />
**/lwc admin convert** - _Convert another plugin's database to LWC._<br />
**/lwc admin clear** - _Either removes all protections or all permissions from the protections._<br />
