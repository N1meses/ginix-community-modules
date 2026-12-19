# nixos-compat

Runs services from NixOS modules on finix.

```nix
nixosCompat = {
  enable = true;
  config = {
    services.miniflux = {
      enable = true;
      adminCredentialsFile = "/etc/miniflux-admin";
    };
  };
};
```

`nixosCompat.config` is evaluated as its own NixOS system, alongside one with nothing
configured. What it adds is translated:

| NixOS | finix |
| --- | --- |
| `systemd.services` | `providers.services.units` |
| `systemd.timers` (and `startAt`) | `providers.scheduler.tasks` |
| `systemd.tmpfiles.rules`, `.settings`, `StateDirectory=` and friends | `providers.services.tmpfiles.rules` |
| `users.users`, `users.groups`, `DynamicUser=` | `users.users`, `users.groups` |
| `environment.etc` | `environment.etc` |
| `environment.systemPackages` | `environment.systemPackages` |
| `services.dbus.packages` | `services.dbus.packages` |

## How services translate

- Only services something starts: wanted by a target reached at boot, pulled in by one that
  is, or run by a timer. Socket-, D-Bus- and path-activated services, and those wanted only by
  sleep, shutdown or rescue targets, are left out with a warning.
- `after` becomes `requires`, since finix's `requires` both pulls in and orders. Targets stand
  for the services they pull in. `network-online.target` becomes `network-online`.
- `ExecStartPre`, `ExecStart`, `EnvironmentFile`, `WorkingDirectory`, `UMask` and
  `LimitNOFILE` become one script. A service `exec`s its `ExecStart`.
- `path` becomes the unit's `path`, without systemd. A timer's task has no environment of its
  own, so its script exports the service's environment and `PATH`.
- Specifiers with a fixed meaning outside systemd (`%n`, `%S`, `%h`, ...) are expanded. Any
  other is named in a warning.
- `Type=notify` reads as `notify` readiness, `Type=forking` with a `PIDFile` as a pid file
  wait.
- `DynamicUser=` becomes a static system user named after the service.
- Sandboxing, resource limits and restart policy are dropped silently. Any other setting it
  does not know is named in a warning.

## Limits

- Units NixOS already has with nothing configured are not translated, even if this
  configuration changes them.
- `ExecStop`, `ExecStartPost` on a service, socket units and `LoadCredential` are not
  supported.
- Timers translate only for the intervals `providers.scheduler` has (`daily`, `hourly`, ...).
- tmpfiles rules translate for the types `providers.services.tmpfiles` has an equivalent for
  (`d`, `D`, `v`, `q`, `Q`, `f`, `F`, `L`, `z`, `Z`, `r`, `R`). Others, such as `C` and `w`,
  are left out with a warning.
- `AmbientCapabilities` is not translated, since `providers.services` has no capabilities
  setting. A non-root service that binds a port below 1024 does not start.
- A unit name shared with a finix module conflicts. Enable a service in one place only.
