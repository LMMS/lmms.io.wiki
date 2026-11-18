You'll need to be granted SSH access by sharing your public key with a server admin.

> [!NOTE]
> See also scripts in [`dev/sql`](../tree/master/dev/sql)

1. At the console, login to MySQL as `lsp`
   ```bash
   mysql -u lsp -p
   ```

2. Select the `lsp` database

   ```sql
   use lsp;
   ```

3. Determine which table you'd like to touch
   ```sql
   show tables;
   ```

   Example:
   ```bash
   # +---------------+
   # | Tables_in_lsp |
   # +---------------+
   # | categories    |
   # | comments      |
   # | files         |
   # | filetypes     |
   # | licenses      |
   # | ratings       |
   # | subcategories |
   # | users         |
   # +---------------+
   # 8 rows in set (0.00 sec)
   ```

3. Determine the table layout by selecting the first record:

   ```sql
   select * from comments limit 1
   ```

   Example:
   ```bash
   # mysql> select * from comments limit 1;
   # +----+---------+---------+---------------------+---------------------------------------------+
   # | id | user_id | file_id | date                | text                                        |
   # +----+---------+---------+---------------------+---------------------------------------------+
   # |  1 |     555 |     555| 2011-02-15 05:22:91  | What a nice song, thanks for sharing!       |
   # +----+---------+---------+---------------------+---------------------------------------------+
   # 1 row in set (0.01 sec)
   ```

4. Delete by `id` or a very unique pattern... Don't forget the semicolon at the end!

   ```mysql
   -- CAREFUL -- CAREFUL --- CAREFUL
   delete from comments where id = 1;
   ```

5. Alternately, you may delete by other fields... 

   ```mysql
   select * from comments where user_id = 555 and file_id = 555;
   (1 row returned)
   -- CAREFUL -- CAREFUL -- CAREFUL
   delete from comments where user_id = 555 and file_id = 555;
   (1 row affected)
   ```

6. Or by pattern... 
   ```mysql
   select * from comments where text like '%very bad word%';
   ```

7. Reset a user's password:
   ```mysql
   update users set password = LOWER(SHA1('some_new_password')) where login = 'some_valid_user_name';
   ```

8. `Ctrl+D` to logout of MySQL
9. `Ctrl+D` again to logout of SSH