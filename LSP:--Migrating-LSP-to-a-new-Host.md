  1.  Obtain a tarball of the SQL database as well as the LSP source code.
  1.  Extract the LSP source code to the future location, i.e.  `DOCUMENT_ROOT/public/lsp/`
  1.  Create an LSP database
```bash
mysql [-u root -p]
create database somedatabase;
exit;
```
  1.  Extract the SQL dump to a temporary location.
  1.  Import the SQL dump
```bash
mysql [-u root -p] somedatabase < lsp_dump.sql
```
  1.  Create a mysql user for LSP
```mysql
create user 'someuser'@'localhost' identified by 'P@SSW0RD';
```
  1.  Grant `someuser` permissions on `somedatabase`
```mysql
grant all privileges on somedatabase.* to 'someuser'@'localhost'
```
  1.  Edit `inc\mysql.inc.php`
```ini
$DB_HOST = "localhost";
$DB_USER = "someuser";
$DB_PASS = "P@SSW0RD";
$DB_DATABASE = "somedatabase";
$PAGE_SIZE = 10;
```

  1.  Edit `inc\config.inc.php`
```ini
$TMP_DIR = '../../../';	// "tmp" is added automatically
$DATA_DIR = '../../../';
$LSP_URL = 'http://lmms.io/lsp/index.php';
```
### Under construction