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