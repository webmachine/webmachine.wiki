## Install Erlang

Make sure that you have a working Erlang/OTP release, see [Installing Erlang](http://docs.basho.com/riak/latest/ops/building/installing/erlang/)
for information on getting Erlang setup on your system.

## Get Webmachine

Get the Webmachine code:

```bash
git clone git://github.com/webmachine/webmachine
```

## Create and use the rebar3 template

See the README.md for how to fetch the [webmachine-rebar3-template](https://github.com/webmachine/webmachine-rebar3-template) rebar3 template, and then invoking it with the name `mywebdemo`. 

Point your web browser at [[http://localhost:8080]] and take a look.

## Next Steps

* Define URI paths for the resource by adding more
  [[dispatch|Dispatching]] terms in `dispatch/0` of 
  `/tmp/mywebdemo/src/mywebdemo_config.erl`; other frameworks refer to these
  as routes.

* Change the [[resource's|Resource Functions]] behavior by modifying
  `/tmp/mywebdemo/src/mywebdemo_resource.erl`

* Check out the [[demo application|Demo]].
