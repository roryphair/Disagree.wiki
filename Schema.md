# Database Schema

***

## <code> users </code>

<table>
<tr> 
<thead>
<th>Column Name</th>
<th>Data Type</th>
<th>Details</th>
</thead>
</tr>
<tbody>
<tr>
<td align='left'> <code> id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, primary key </td>
</tr>
<tr>
<td align='left'> <code> username </code> </td>
<td align='center'> string </td>
<td align='left'> not null, indexed, unique </td>
</tr>
<tr>
<td align='left'> <code> email </code> </td>
<td align='center'> string </td>
<td align='left'> not null, indexed, unique </td>
</tr>
<tr>
<td align='left'> <code> password_digest </code> </td>
<td align='center'> string </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> session_token </code> </td>
<td align='center'> string </td>
<td align='left'> not null, indexed, unique </td>
</tr>
<tr>
<td align='left'> <code> created_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> updated_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
</tbody>
</table> 

* index on <code>username, unique: true</code>

* index on <code>email, unique: true</code>

* index on <code>session_token, unique: true</code>

***

## <code> servers </code>

<table>
<tr> 
<thead>
<th>Column Name</th>
<th>Data Type</th>
<th>Details</th>
</thead>
</tr>
<tbody>
<tr>
<td align='left'> <code> id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, primary key </td>
</tr>
<tr>
<td align='left'> <code> name </code> </td>
<td align='center'> string </td>
<td align='left'> not null, indexed, unique </td>
</tr>
<tr>
<td align='left'> <code> admin_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, unique </td>
</tr>
<tr>
<td align='left'> <code> public </code> </td>
<td align='center'> bool </td>
<td align='left'> </td>
</tr>
<tr>
<td align='left'> <code> created_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> updated_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
</tbody>
</table> 

* index on <code>name, unique: true</code>
* <code>admin_id </code> references <code> users </code>

***

## <code> users_on_server </code>

<table>
<tr> 
<thead>
<th>Column Name</th>
<th>Data Type</th>
<th>Details</th>
</thead>
</tr>
<tbody>
<tr>
<td align='left'> <code> id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, primary key </td>
</tr>
<tr>
<td align='left'> <code> user_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, indexed, unique </td>
</tr>
<tr>
<td align='left'> <code> server_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, unique </td>
</tr>
<tr>
<td align='left'> <code> role </code> </td>
<td align='center'> string </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> created_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
</tbody>
</table> 

* <code>user_id </code> references <code> users </code>
* <code>server_id </code> references <code> servers </code>
* index on <code>[:user_id, :server_id], unique: true</code>


***

## <code> channels </code>

<table>
<tr> 
<thead>
<th>Column Name</th>
<th>Data Type</th>
<th>Details</th>
</thead>
</tr>
<tbody>
<tr>
<td align='left'> <code> id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, primary key </td>
</tr>
<tr>
<td align='left'> <code> server_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, indexed, unique </td>
</tr>
<tr>
<td align='left'> <code> name </code> </td>
<td align='center'> string </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> created_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> updated_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
</tbody>
</table> 

* <code>server_id </code> references <code> servers </code>
* index on <code>[:server_id, :name], unique: true</code>

***
## <code> channel_chats </code>

<table>
<tr> 
<thead>
<th>Column Name</th>
<th>Data Type</th>
<th>Details</th>
</thead>
</tr>
<tbody>
<tr>
<td align='left'> <code> id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, primary key </td>
</tr>
<tr>
<td align='left'> <code> channel_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, indexed </td>
</tr>
<tr>
<td align='left'> <code> user_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, indexed </td>
</tr>
<tr>
<td align='left'> <code> body </code> </td>
<td align='center'> string </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> created_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
</tbody>
</table> 

* <code>user_id </code> references <code> users </code>
* <code>channel_id </code> references <code> channels </code>
* index on <code>[:channel_id, :user_id], unique: true</code>

***
## <code> private_chats </code>

<table>
<tr> 
<thead>
<th>Column Name</th>
<th>Data Type</th>
<th>Details</th>
</thead>
</tr>
<tbody>
<tr>
<td align='left'> <code> id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, primary key </td>
</tr>
<tr>
<td align='left'> <code> author_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, indexed </td>
</tr>
<tr>
<td align='left'> <code> receiver_id </code> </td>
<td align='center'> integer </td>
<td align='left'> not null, indexed </td>
</tr>
<tr>
<td align='left'> <code> body </code> </td>
<td align='center'> string </td>
<td align='left'> not null </td>
</tr>
<tr>
<td align='left'> <code> created_at </code> </td>
<td align='center'> datetime </td>
<td align='left'> not null </td>
</tr>
</tbody>
</table> 

* <code>author_id </code> references <code> users </code>
* <code>receiver_id </code> references <code> users </code>

***

