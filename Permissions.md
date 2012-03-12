<table>
	<tr>
		<th> Node </th>
		<th> Description </th>
	</tr>

	<tr>
		<td> lwc.protect </td>
		<td>
			The main permission node that should be given to players. It allows players to:
			<ul>
				<li>Create and remove their own protections</li>
				<li>Viewing the owner of any protection</li>
				<li>Setting non-Admin flags and modes</li>
				<li>Unlock password-protected chests</li>
			</ul>
		</td>
	</tr>

	<tr>
		<td> lwc.mod </td>
		<td>
			Allows the player to open any LWC protection, but does not give them destructive powers such as being able to remove a protection or access to <code>/lwc admin</code>
		</td>
	</tr>
	
	<tr>
		<td> lwc.admin </td>
		<td>
			Gives the player <b>absolute</b> access to LWC. It gives them <b>destructive</b> powers along with the ability to view <b>and remove</b> any protection at will. The player can essentially <b>delete every protection</b> if they are not careful with one command. They also have access to any command under <code>/lwc admin</code>
		</td>
	</tr>
</table>

## lwc.protect
A note on lwc.protect, it is basically the same as giving the following permission nodes, if you wished to fine tune what is given:
<table>
	<tr> <td> lwc.create.* </td> </tr>
	<tr> <td> lwc.modify </td> </tr>
	<tr> <td> lwc.unlock </td> </tr>
	<tr> <td> lwc.info </td> </tr>
	<tr> <td> lwc.remove </td> </tr>
	<tr> <td> lwc.flag.* </td> </tr>
</table>

## Advanced permissions

<table>
	<tr>
		<th> Node </th>
		<th> Description </th>
	</tr>

	<tr>
		<td> lwc.admin.remove </td>
		<td>
			Allows the player to remove any protection using <code>/remove</code> or simply destroying the block normally.
		</td>
	</tr>
	
	<tr>
		<td> lwc.admin.<code>command</code> </td>
		<td>
			Aside from <code>lwc.admin.remove</code>, any other lwc.admin permission only gives the command from <code>/lwc admin</code>. <br/>
			For example, `lwc.admin.cleanup` will give the player access to just <code>/lwc admin cleanup</code>
		</td>
	</tr>
</table>