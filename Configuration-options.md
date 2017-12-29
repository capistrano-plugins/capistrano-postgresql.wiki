This page is not a required read. Consult it only if you're looking for something specific.

This plugin should just work with no configuration whatsoever. However, configuration is possible. Put all your configs in capistrano stage files i.e. `config/deploy/production.rb`.

Here's the list of options and the defaults for each option:

* `set :system_user`<br/>
Default `root`. Set this option to the user with access to all deployment hosts.

* `set :pg_database`<br/>
Name of the database for your app. Defaults to `#{application}_#{stage}`,
example: `myface_production`.

* `set :pg_user`<br/>
Name of the database user. Defaults to whatever is set for `pg_database`
option.

* `set :pg_password`<br/>
Password for the database user. By default this option is not set and a
**new random password** is generated each time you create a new database.<br/>
If you set this option to `"some_secure_password"` - that will be the db user's
password. Keep in mind that having a hardcoded password in `deploy.rb` (or
anywhere in version control) is a bad practice.<br/>
I recommend sticking to the default and generating a new secure and random
password each time a db user is generated. That way you don't have to worry
about it or try to remember it.

* `set :pg_ask_for_password`<br/>
Default `false`. Set this option to `true` if you want to be prompted for the
password when database user is created. This is safer than setting the password
via `pg_password`. The downside is you have to choose and remember
yet another password.<br/>

Versions < `v4.8.0` : `pg_password` takes precedence over `pg_ask_for_password`

Versions >= `v4.8.0` : `pg_password` is ignored if `pg_ask_for_password` is true.


* `set :pg_system_user`<br/>
Default `postgres`. Set this option to the user that owns the postgres process
on your system. Normally the default is fine, but for instance on FreeBSD the
default prostgres user is `pgsql`.

* `set :pg_system_db`<br/>
Default `postgres`. Set this if the system database don't have the standard name.
Usually there should be no reason to change this from the default.

* `set :pg_extensions`<br/>
Defaults to empty array `[]`. If for example, you want to install "hstore" extension, just add add it to the array with `set :pg_extension, ["hstore"]`.

* `set :pg_use_hstore` (deprecated, use `pg_extensions` option)<br/>
Default `false`. If true, the `postgresql:add_hstore` task is executed and the hstore extension 
is added to `:pg_database`.

`database.yml` template-only settings:

* `set :pg_env`<br/>
DB environment. Defaults to the value of `rails_env` option. If `rails_env` is
not set, it defaults to `stage` option.

* `set :pg_encoding`<br/>
`encoding` config in `database.yml` template. Defaults to `unicode`.

* `set :pg_pool`<br/>
Pool config in `database.yml` template. Defaults to `5`.

* `set :pg_host`<br/>
`hostname` config in `database.yml` template. Defaults to `localhost`.

Versions >= `v4.8.0`

* `set :pg_socket`<br/>
Defaults to an empty string

* `set :pg_port`<br />
Defaults to 5432.

* `set :pg_timeout`<br />
Defaults to 5000 (5 seconds; activerecord default).
