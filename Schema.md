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



