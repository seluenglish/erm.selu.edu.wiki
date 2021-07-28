This page is intended for SELU IT staff and future developers/maintainers of the `english.selu.edu` website.

Old server: `147.174.1.33`

New server: `147.174.3.208`

Repository of old PHP-based Ruskin site before rewriting in Javascript: https://github.com/GarthKiepper/Ruskin/

## Services
Before we migrated to the new server, we used Apache as our webserver. We now use Nginx.
 * MongoDB
 * MariaDB
 * Nginx
 * PM2

### Important folders
Web root for nginx: `/home/webmaster/ruskin-stuffs/web-root`

Web root for pm2: `/home/webmaster/ruskin-stuffs/search`

### PM2
The new Ruskin website is built using Javascript. It is run using PM2. If you are not aware, PM2 is similar to Nginx and its ability to route requests to services. In our case, PM2 has our Ruskin site run using Node.

PM2 is running under the `webmaster` user, so we must switch to that user first:
```
su webmaster
```

The following commands can then be used:
* Show running applications in PM2: `pm2 list`
* Start the `search` application in PM2: `pm2 start search`
* Stop the `search` application in PM2: `pm2 stop search`

For example, if we execute `pm2 list` we can see that PM2 is running our application named `search`:
```
─webmaster@english ~/search  ‹dev*› 
╰─$ pm2 list                                                                                                                                              1 ↵
┌──────────┬────┬─────────┬──────┬───────┬────────┬─────────┬────────┬─────┬───────────┬───────────┬──────────┐
│ App name │ id │ version │ mode │ pid   │ status │ restart │ uptime │ cpu │ mem       │ user      │ watching │
├──────────┼────┼─────────┼──────┼───────┼────────┼─────────┼────────┼─────┼───────────┼───────────┼──────────┤
│ search   │ 0  │ N/A     │ fork │ 14467 │ online │ 1181    │ 0s     │ 0%  │ 13.6 MB   │ webmaster │ disabled │
└──────────┴────┴─────────┴──────┴───────┴────────┴─────────┴────────┴─────┴───────────┴───────────┴──────────┘
 Use `pm2 show <id|name>` to get more details about an app
```

## Check Status
In the terminal, run the following command: <br/>
``` $ systemctl status ```

```
Output: 
● erm.selu.edu
    State: running
     Jobs: 0 queued
   Failed: 0 units
    Since: Tue 2021-06-29 10:35:17 CDT; 3 weeks 6 days ago
    more ...
```
If the ` State ` is degraded, then run the following commands to list the ` Failed ` units: <br />
```$ systemctl --failed ```

It displays:
```
  UNIT                     LOAD   ACTIVE SUB    DESCRIPTION
● mongod.service           loaded failed failed High-performance, schema-free document-oriented database
● rh-php70-php-fpm.service loaded failed failed The PHP FastCGI Process Manager

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of SUB.
SUB    = The low-level unit activation state, values depend on unit type.

2 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.

```
For the ` webmaster `:
Run the following command in the terminal: <br />
```$ systemctl reset-failed ```

## Deployment
There are two scripts used for deployment. These are intended to be executed from your local machine and aid in deploying to the server.

`copy_files_to_gen.bash`

https://github.com/GarthKiepper/Ruskin/blob/master/_Resources/Scripts/copy_files_to_gen.bash

`upload_to_server.bash`

https://github.com/GarthKiepper/Ruskin/blob/master/_Resources/Scripts/upload_to_server.bash