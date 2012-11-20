# Deployment

This document describes deploying/installing Checkpoint on a single server in such a way that it can easily be scaled up to a larger cluster. Installation and configuration is done manually, although in production a configuration management system (such as Puppet or Chef) and a proper deployment system (such as Capistrano) should be used - this is left as an exercise for the reader.

## Overview

The following components are used:

* [Unicorn](http://unicorn.bogomips.org/): Ruby HTTP application server
* [Nginx](http://nginx.org/): proxies requests to Unicorn, and serves static assets from the public/ directory
* [HAProxy](http://haproxy.1wt.eu/): load-balances requests to multiple servers, and routes requests to the proper application
* [PostgreSQL](http://www.postgresql.org/): database backend
* [Memcached](http://memcached.org/): data cache