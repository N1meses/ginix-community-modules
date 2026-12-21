# nixos-graft

Runs services from NixOS modules on finix.

```nix
nixosGraft = {
  enable = true;
  config = {
    services.miniflux = {
      enable = true;
      adminCredentialsFile = "/etc/miniflux-admin";
    };
  };
};
```

`nixosGraft.config` is evaluated as its own NixOS system, alongside one with nothing
configured. What it adds is translated:

| NixOS | finix |
| --- | --- |
| `systemd.services` | `providers.services.units` |
| `systemd.timers` (and `startAt`) | `providers.scheduler.tasks` |
| `systemd.tmpfiles.rules`, `.settings`, `StateDirectory=` and friends | `providers.services.tmpfiles.rules` |
| `users.users`, `users.groups`, `DynamicUser=` | `users.users`, `users.groups` |
| `environment.etc`, except `pam.d/` | `environment.etc` |
| `environment.systemPackages` | `environment.systemPackages` |
| `networking.firewall` ports | `providers.firewall` |
| `services.dbus.packages`, except NixOS's system profile | `services.dbus.packages` |
| `security.wrappers` | `security.wrappers` |

## How services translate

- Only services something starts: wanted by a target reached at boot, pulled in by one that
  is, or run by a timer. Socket-, D-Bus- and path-activated services, and those wanted only by
  sleep, shutdown or rescue targets, are left out with a warning.
- `after` becomes `requires`, since finix's `requires` both pulls in and orders. Targets stand
  for the services they pull in. `network-online.target` becomes `network-online`.
- `ExecStartPre`, `ExecStart`, `EnvironmentFile`, `WorkingDirectory`, `UMask` and `Limit*`
  become one script. A service `exec`s its `ExecStart`.
- `Limit*` are set with `ulimit` in that script, all but `LimitNICE` and `LimitRTTIME`. The
  service sets them itself, so it can lower them, but not raise them above what it inherits.
- `path` becomes the unit's `path`, without systemd. A timer's task has no environment of its
  own, so its script exports the service's environment and `PATH`.
- Specifiers with a fixed meaning outside systemd (`%n`, `%S`, `%h`, ...) are expanded. Any
  other is named in a warning.
- `Type=notify` reads as `notify` readiness, `Type=forking` with a `PIDFile` as a pid file
  wait, `Type=dbus` as a wait until its `BusName` is taken on the system bus.
- `StateDirectory=` and friends become tmpfiles rules, and their paths are set in
  `$STATE_DIRECTORY`, `$RUNTIME_DIRECTORY`, ... as systemd does.
- `DynamicUser=` becomes a static system user named after the service.
- Every setting that is dropped is named in a warning, as is every value that can't be
  expressed (an unparseable time span or limit). That includes systemd's sandboxing, which
  providers.services has none of: a grafted service runs with less isolation than on NixOS.
  Restart policy and resource control (`Restart`, `MemoryMax`, ...) are named too: the
  implementation decides how a unit restarts. Only settings without effect here
  (`Standard*`, `Syslog*`, `NotifyAccess`, ...) are dropped quietly.

## Limits

- Units NixOS already has with nothing configured are not translated, even if this
  configuration changes them.
- `ExecStop`, `ExecStartPost` on a service, socket units and `LoadCredential` are not
  supported.
- PAM and polkit belong to ginix. NixOS PAM services are left out and named in a warning;
  define them in `security.pam.services`. A configuration that enables polkit gets a warning
  to enable ginix's `services.polkit`, and its `security.polkit.extraConfig` is left out.
- `systemd.user.services` are not translated: ginix runs no user service manager.
- A unit defined only by a unit file in `systemd.packages`, with neither `ExecStart` nor
  `Type` set in Nix, is left out: the unit file is not read.
- Timers translate only for the intervals `providers.scheduler` has (`daily`, `hourly`, ...).
- tmpfiles rules translate for the types `providers.services.tmpfiles` has an equivalent for
  (`d`, `D`, `v`, `q`, `Q`, `f`, `F`, `L`, `z`, `Z`, `r`, `R`). Others, such as `C` and `w`,
  are left out with a warning.
- `AmbientCapabilities` is not translated, since `providers.services` has no capabilities
  setting. A non-root service that binds a port below 1024 does not start.
- Ports opened for one interface (`networking.firewall.interfaces.<name>`) stay closed:
  ginix's firewall has no per-interface ports.
- A service ginix has a module for, enabled both there and here, makes the evaluation fail
  on conflicting units. A warning points out services ginix has natively, when its module is
  imported.
