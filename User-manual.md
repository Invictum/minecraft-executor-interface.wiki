### Installation and configuration
Just copy latest version of MEI plugin to your server `plugins` folder.

After next launch of your server, it will generate default config file in `plugins/MEI/config.yml` with next content:
```
backend: "MySql"
MySql:
  connectionString: "jdbc:mysql://host:3306/database"
  username: "login"
  password: "password"
  queue_table: "mei_queue"
  schedule_table: "mei_schedule"
interval: 60
```
Where: 
* backend - backend type (be careful, this field case sensitive), default value 'MySql';
* MySql - setting to connect MySql backend:
  * connectionString - String to database connect. For example: jdbc:mysql://`host`:`port`/`database`
    * host - mysql host, for example 'example.com' or 'localhost' for local sql server;
    * port - mysql port, default mysql port is '3306';
    * database - database name;
  * username - MySql user name;
  * password - MySql user password;
  * queue_table - MEI pool table name;
  * schedule_table - MEI schedule table name;
* interval - period to check for new items in backend in seconds, default value 60.

If configuration correct, plugin will generate backend, for example create tables for MySql backend if there no one. Otherwise plugin will stop work until provide correct backend configuration. To avoid several launches of your server, you can copy configuration example to your server, but make sure that your plugin version is up to date.

### Web channel usage
TBD