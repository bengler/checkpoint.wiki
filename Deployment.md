# Deployment

This document describes deploying/installing Checkpoint on a single server in such a way that it can easily be scaled up to a larger cluster. Installation and configuration is done manually, although in production a configuration management system (such as Puppet or Chef) and a proper deployment system (such as Capistrano) should be used - this is left as an exercise for the reader.

## Overview

The following components are used:

* [Ruby](http://www.ruby-lang.org/): the programming language that Checkpoint is written in
* [PostgreSQL](http://www.postgresql.org/): database backend
* [Memcached](http://memcached.org/): data cache
* [Unicorn](http://unicorn.bogomips.org/): Ruby HTTP application server
* [Nginx](http://nginx.org/): proxies requests to Unicorn, and serves static assets from the public/ directory
* [HAProxy](http://haproxy.1wt.eu/): load-balances requests to multiple servers, and routes requests to the proper application

## Ruby

Checkpoint is written for Ruby 1.9. You may want to patch it with [David Celis' patchset](https://gist.github.com/4060622), which includes significant boot-time and run-time performance improvements, as well as the copy-on-write friendly garbage collector backported from Ruby 2.0 for more efficient memory usage (especially coupled with Unicorn preloading).

Checkpoint uses Bundler to manage its runtime dependencies, so the Bundler gem must be installed om the system:

    $ gem install bundler

## PostgreSQL

Install and configure PostgreSQL as appropriate for your environment. Make sure to do some basic [performance tuning](http://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server) - in particular, examine the settings for `shared_mem`, `work_mem`, `effective_cache_size`, `effective_io_concurrency`, and `checkpoint_segments`.

PostgreSQL can run on the same server as the application, or on a dedicated server. For reliability it is recommended to use multiple database servers in a master/slave setup, although Checkpoint can currently only use a single server for queries (ie. it cannot spread its work load across multiple database servers).

PostgreSQL uses the special `template1` database as a template for subsequent databases. Make sure it uses `UTF8` encoding and `en_US.UTF-8` collation so that any databases you create will inherit the proper settings:

    $ psql -l
                              List of databases
          Name      |   Owner   | Encoding |   Collate   | Ctype |   Access privileges 
    ----------------+-----------+----------+-------------+-------+------------------------
     postgres       | postgres  | UTF8     | en_US.UTF-8 | UTF-8 |
     template0      | postgres  | UTF8     | en_US.UTF-8 | UTF-8 | =c/postgres           +
                    |           |          |             |       | postgres=CTc/postgres
     template1      | postgres  | UTF8     | en_US.UTF-8 | UTF-8 | =c/postgres           +
                    |           |          |             |       | postgres=CTc/postgres
    (3 rows)

If the settings of `template1` are incorrect, the easiest way to fix it is to delete the entire PostgreSQL data directory and re-initialize it (the filesystem paths on your system may differ):

    $ /etc/init.d/postgresql stop
    $ rm -rf /var/lib/postgresql/9.2
    $ initdb --pgdata /var/lib/postgresql/9.2 --encoding utf8 --locale en_US.UTF-8
    $ /etc/init.d/postgresql start

Once PostgreSQL is up and running, you need to create a user and database for Checkpoint:

    $ createuser --pwprompt checkpoint
    $ createdb --encoding utf8 --locale en_US.UTF-8 --owner checkpoint checkpoint_production

Finally, verify that the user and database is set up correctly:

    $ psql --username checkpoint --password --command 'SELECT 1 AS ok' checkpoint_production
    Password for user checkpoint: 
     ok 
    ----
      1
    (1 row)

## Memcached

Install and configure Memcached as appropriate for your environment. Make sure it uses a decent amount of memory by setting the -m option.

Checkpoint uses [Dalli](https://github.com/mperham/dalli) as a Memcache client, which supports hashing of keys to multiple servers, and also handles server outages properly. This means that you can set up a cluster of Memcache servers to provide a larger cache space, and only lose part of the cache in case of server downtime.

## Checkpoint

To fetch the source code, run:

    $ git clone https://github.com/bengler/checkpoint.git /srv/checkpoint
    $ cd /srv/checkpoint

Next, install the gem dependencies using Bundler (the --deployment flag tells Bundler to install the gems for this app separately, under `vendor/bundle/`):

    $ bundle install --deployment

When gems are installed with Bundler, you must make sure that you run any application commands via `bundle exec`, so that it can set up the necessary environment. You should also provide the `RACK_ENV` environment variable, set to `production` for production systems. App commands will typically be prefixed with `RACK_ENV=production bundle exec`.

Finally, set up the database connection info in the file `config/database.yml` (see `config/database-example.yml` for an example), and create the basic database structure by running:

    $ RACK_ENV=production bundle exec rake db:migrate