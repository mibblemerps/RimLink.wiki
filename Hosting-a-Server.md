First you need to download the server files. These can be obtained from the [releases page](https://github.com/mitchfizz05/RimLink/releases).

Then you can edit the server config file (`server-settings.json`). A setting of note in there is anticheat (defaults to off).

Try and run the server. It will try to obtain the RimWorld assembly (a required dependency that I legally cannot distribute) from the default RimWorld Steam install directory. If it cannot find it, it will direct you to copy it yourself. You'll then have to restart the server.

You'll have to port forward the server through your router if you want it to be accessible outside of your network. RimLink uses port `35562` over TCP.

At this point the server is fully functional. Type `help` for a basic command list.

## Linux
> ⚠ At the moment there is a bug that causes the server to use 100% CPU when running on Linux via Mono. See [Issue #37](https://github.com/mitchfizz05/RimLink/issues/37).

The server can be run via Mono on Linux. On a Debian/Ubuntu based system, run `sudo apt install mono-complete`, then run the server with `mono TradeServer.exe`.
