# Zabbix Agent for Unraid

The official static [Zabbix](https://www.zabbix.com) agent (`zabbix_agentd`), 7.0 LTS or 8.0 LTS, as a native Unraid plugin.
It sees the host directly — CPU, memory, disks, filesystems, network, the array — without a container
or bind mounts.

The plugin downloads the agent from `cdn.zabbix.com` and checks its SHA256; nothing is rebuilt.

**Agent version:** pick it under *Settings* → *Network Services* → *Zabbix Agent* to match your Zabbix server.
Agent 7.0 (the default) works with Zabbix server 7.0 and newer. Agent 8.0 needs Zabbix server 8.0: an agent newer
than the server does not work. With server 8.0 and agent 7.0 the agent connects and most data comes in, but the
8.0 "Linux by Zabbix agent" template reads network interfaces, disks and filesystems with keys added in agent 8.0
(`net.if.get`, `vfs.dev.get`, `vfs.fs.get[short]`), so those items stay unsupported; choose agent 8.0 for them.
Do not import the 7.0 template on an 8.0 server: it has the same UUID and replaces the built-in 8.0 template for
every host.

Support: [Unraid forum thread](https://forums.unraid.net/topic/200922-plugin-zabbix-agent/)

## Install

Unraid → *Plugins* → *Install Plugin*, paste:

```
https://github.com/vrx-666/unraid-zabbix-agent/releases/latest/download/zabbix-agent.plg
```

## Configuration

*Settings* → *Network Services* → *Zabbix Agent*:

| Field | Agent option | |
|---|---|---|
| Agent version | – | 7.0 or 8.0, to match the Zabbix server. Downloaded on *Apply*; the agent restarts with it |
| Zabbix server | `Server` | Servers allowed to poll the agent (passive checks) |
| Active checks server | `ServerActive` | Server the agent sends active checks to; empty = passive only |
| Hostname | `Hostname` | Must match the host name in Zabbix; empty = the Unraid server name |
| Host metadata | `HostMetadata` | Lets the Zabbix server add the host by itself ([autoregistration](https://www.zabbix.com/documentation/7.0/en/manual/discovery/auto_registration)) |
| Advanced | anything else | Any other agent option, one per line |

The options are those of the Zabbix agent, described in the
[Zabbix documentation](https://www.zabbix.com/documentation/7.0/en/manual/appendix/config/zabbix_agentd).
*Apply* checks the settings with the agent first: if it rejects them, nothing is saved and the error is shown.
Otherwise the agent restarts with them.

The settings are stored in `/boot/config/plugins/zabbix-agent/zabbix_agentd.conf` and the agent version in
`agent.cfg` next to it (`AGENT="8.0"`; no file means 7.0). Both survive plugin updates and removal. The
downloaded agents are kept there too, so a boot needs no network. You can also edit it by hand and run `/etc/rc.d/rc.zabbix-agent restart`.

On the Zabbix server, add the host with the "Linux by Zabbix agent" template and, for the array and disks,
the "Unraid by Zabbix agent" template (see [Unraid keys](#unraid-keys)).

The static agent from Zabbix is built without TLS, so the traffic between agent and server is not encrypted.

## Security

The agent runs as root, because SMART needs it. To keep a compromised Zabbix server from using it against
Unraid, only the keys of the "Linux by Zabbix agent" template (7.0 and 8.0) and the Unraid keys below are allowed;
everything else (`system.run`, reading arbitrary files, web requests, port checks, ...) is denied, and
no allowed key accepts `..` in its parameters. The rules are in `/etc/zabbix/` and are replaced on every
update. To allow more keys, add `AllowKey=` lines under *Advanced*: your settings are read before the plugin's
rules, so they win. Keys with `..` in a parameter stay denied whatever you allow.

`./test.sh 7.0` and `./test.sh 8.0` check this against the real agent: every key of that version's template works,
the dangerous ones are denied.

## Unraid keys

| Key | Value |
|---|---|
| `unraid.array.state` | Array state: `STARTED`, `STOPPED`, ... |
| `unraid.disks` | All disks as JSON (status, temperature, errors, spun down), read from Unraid without waking disks |
| `unraid.smart.health[sdX]` | SMART health: `PASSED` (ATA, NVMe) or `OK` (SAS) when healthy, `FAILED!` or a SAS reason when not, `STANDBY` for a sleeping disk (not woken) |

The template [`zbx_unraid_by_zabbix_agent.yaml`](templates/zbx_unraid_by_zabbix_agent.yaml) (also attached to every
release) uses them: array state, and for every array and pool disk its status, errors, temperature and SMART health,
with triggers. Import it in *Data collection > Templates > Import* (Zabbix 7.0 or newer). The temperature threshold
is the macro `{$UNRAID.DISK.TEMP.MAX}` (50 °C); set it per disk with a context, e.g. `{$UNRAID.DISK.TEMP.MAX:"cache"}`.

## Updates and tests

New Zabbix 7.0.x and 8.0.x agents are picked up automatically: a daily job opens a pull request with the new version
and its SHA256, and a release follows once it is merged. `./test-unraid.sh <version>` unpacks an Unraid release and,
in a chroot, installs the plugin with Unraid's own plugin manager, queries the agent and the Unraid keys, runs the
settings page's save logic under that release's PHP, switches to agent 8.0 and back, and removes the plugin. CI runs it on 7.0.0, the latest of
each 7.x line and the current beta/rc.

## License

Zabbix is licensed under the AGPL-3.0; the plugin files in this repository are under the same licence.
