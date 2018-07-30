Logging in Sinatra can be deceptively difficult to set up in a consistent and elegant way. Some background reading:

* [Production Logging in Sinatra](https://spin.atomicobject.com/2013/11/12/production-logging-sinatra/)
* [Sinatra Recipies](http://recipes.sinatrarb.com/p/middleware/rack_commonlogger)
* [Sinatra Issue 484](https://github.com/sinatra/sinatra/issues/484)

## Basic Setup

Ditty provides a Singleton logging interface in `Ditty::Services::Logger`. It responds to all the methods the standard ruby `Logger` class responds to, but is configurable through the `Ditty::Services::Settings` and supports logging to multiple endpoints. By default all logs are sent to `stdout`.

## Configuration

TODO

## How do I get this in vanilla Sinatra?

TODO