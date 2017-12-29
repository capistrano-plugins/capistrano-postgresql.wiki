This page is for those that want to learn more about the plugin internals. Reading this page is not required for successfully using the plugin.

Check here for full capistrano deployment flow
[http://capistranorb.com/documentation/getting-started/flow/](http://capistranorb.com/documentation/getting-started/flow/).

The following tasks run during the `setup` task:
* `postgresql:remove_app_database_yml_files`<br/>
deletes old yml files from all app role servers. Allows you to avoid having to manually delete the files on your web/app servers to get a new pool size for example.
* `postgresql:create_db_user`<br/>
creates a postgresql user. Password for the user is automatically generated and used in the next steps.
* `postgresql:create_database`<br/>
creates database for your app.
* `postgresql:add_extensions`<br/>
creates all extensions you specify in your config/deploy/{environment}.rb files.
* `postgresql:generate_database_yml_archetype`<br/>
creates a `database.yml` file and copies it to `#{deploy_path}/db/database.yml` on the primary `db` server.
* `postgresql:generate_database_yml`<br/>
copies `database.yml` file from the primary `db` server to `#{shared_path}/config/database.yml` on release server(s).
* `postgresql:add_hstore`<br/>
creates the hstore extension for your application database. This task only runs
if `:pg_use_hstore` is set to true (see [Configuration Options](https://github.com/capistrano-plugins/capistrano-postgresql/wiki/Configuration-options)).

Also, the plugin ensures `config/database.yml` is symlinked from `shared_path`.
The above tasks are all you need for getting a Rails app to work with PostgreSQL.