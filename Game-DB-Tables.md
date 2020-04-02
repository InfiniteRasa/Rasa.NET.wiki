Here we document the structures of the database tables. These tables will come mostly from the character database, but sometimes from the world database. The goal is to have a documentation where we can see which columns of which table appears in which packets. And maybe finding new columns based on the packets.

---

<table>
<tr>
<th>Table groups</th>
</tr>
<tr>
<td><a href="#character-database-tables">Character database tables</a></td>
</tr>
</table>

---

# Character database Tables
<table>
<tr>
<th>Table</th>
</tr>
<tr>
<td><a href="#account">Account</a></td>
</tr>
</table>

---

## Account

This table stores the account-wide information. It doesn't store authentication data, the auth database's account table stores that, but this is separated

<table>
<tr>
<th>Field</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td>id</td>
<td>INT(11) UNSIGNED</td>
<td>Unique id.</td>
</tr>
<tr>
<td>email</td>
<td>VARCHAR(255)</td>
<td>The email address.</td>
</tr>
<tr>
<td>name</td>
<td>VARCHAR(64)</td>
<td>The username.</td>
</tr>
<tr>
<td>level</td>
<td>TINYINT(3) UNSIGNED</td>
<td>The user level. (none, vip, admin, etc...)</td>
</tr>
<tr>
<td>family_name</td>
<td>VARCHAR(64)</td>
<td>The account's family name.</td>
</tr>
<tr>
<td>selected_slot</td>
<td>TINYINT(3) UNSIGNED</td>
<td>The last selected slot int he character selection.</td>
</tr>
<tr>
<td><div id="account-table-canskipbootcamp" style="color: red;"></div>can_skip_bootcamp</td>
<td>BIT(1)</td>
<td>Can skip bootcamp flag.</td>
</tr>
<tr>
<td>last_ip</td>
<td>VARCHAR(15)</td>
<td>The IP address of the last login.</td>
</tr>
<tr>
<td>last_login</td>
<td>DATETIME</td>
<td>The date of the last login.</td>
</tr>
<tr>
<td>created_at</td>
<td>TIMESTAMP </td>
<td>Technical, the creation time of this database row.</td>
</tr>
</table>

---

# DEV copiable empty table for database
## Table name

DEV table description

<table>
<tr>
<th>Field</th>
<th>Type</th>
<th>Description</th>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
</table>