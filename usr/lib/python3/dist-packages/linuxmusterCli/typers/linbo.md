# linbo

Manage LINBO images and groups.

## Usage

```
lmncli linbo COMMAND [OPTIONS]
```

## Commands

### `groups`

List LINBO groups (`start.conf.*` files under `/srv/linbo`) and the number of devices assigned to each.

| Option | Description |
|---|---|
| `--school`, `-s` | Target school (default: `default-school`) |

```
lmncli linbo groups --school default-school
```

### `images`

List all available LINBO images: size, backups, and differential image info.

```
lmncli linbo images
```

### `lastsync`

Display the last synchronisation date of all devices, or only those in GROUP.

| Option | Description |
|---|---|
| `GROUP` (argument, optional) | Restrict to a single LINBO group |
| `--school`, `-s` | Accepted but currently has no effect on the result |

```
lmncli linbo lastsync win10
```

### `drivers`

Manage Windows driver profiles: which drivers a client model gets after a sync of a LINBO image. A profile is a folder below `/srv/linbo/drivers` with a `match.conf` (DMI vendor and product) and the driver files. Profiles are server-wide, not per school; the hardware inventory is per school.

Clients are matched like LINBO does it at sync time: the vendor is equal (or `*`), and the client's product name contains the profile's product (or it is `*`), both case-sensitive. For Lenovo the product name is the machine type model (e.g. `21L4S00P00`), which differs per configuration; a profile with the machine type `21L4` matches all of them.

The hardware inventory comes from the `<host>_hwinfo.gz` a client uploads to `/var/log/linuxmuster/linbo` when it boots LINBO.

| Command | Description |
|---|---|
| `models` | Client models of the hardware inventory: vendor, product, version, number of hosts, matching profile and its image |
| `profiles` | All profiles with their match and image |
| `show PROFILE` | One profile, its path, image and the hosts of the inventory it matches |
| `create PROFILE` | Create a profile from `--from-host HOST`, or from `--vendor` and `--product`; asks before creating |
| `match PROFILE --vendor V --product P` | Change the vendor and product a profile matches |
| `assign PROFILE IMAGE` | Assign a profile to an image; clients get its drivers at their next sync |
| `unassign PROFILE` | Remove a profile's image assignment |
| `delete PROFILE` | Delete an unassigned profile with its driver files; asks before deleting |

| Option | Description |
|---|---|
| `--school`, `-s` | `models`, `show`, `create`: school of the hardware inventory (default: `default-school`) |
| `--from-host` | `create`: take vendor and product from this client's inventory; for Lenovo the machine type |
| `--vendor`, `--product` | `create`: override or replace the values from `--from-host`; `match`: the new values |
| `--yes`, `-y` | `create`, `delete`: do not ask for confirmation |

```
lmncli linbo drivers models
lmncli linbo drivers create lenovo-l14g5 --from-host r101-pc01
# copy the drivers to /srv/linbo/drivers/lenovo-l14g5/
lmncli linbo drivers assign lenovo-l14g5 win11
```
