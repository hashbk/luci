# luci-app-rustdesk-server

LuCI web interface for managing [RustDesk Server](https://github.com/databk/rustdesk-server) on OpenWrt.

RustDesk is a full-featured open source remote control alternative to TeamViewer and AnyDesk. This LuCI application provides a web-based interface to configure and manage the self-hosted RustDesk server components (hbbs and hbbr) on OpenWrt routers.

## Features

- **Service Management** - Start/Stop/Restart services directly from the UI
- **Boot Enable/Disable** - Toggle service startup at boot
- **Status Monitoring** - Real-time status of HBBS and HBBR services with live polling
- **Public Key Display** - View and copy the generated public key for client configuration
- **Key Regeneration** - Regenerate encryption keys when needed
- **Log Viewer** - View service logs with auto-refresh and auto-scroll features
- **Firewall Hints** - Displays required ports for manual firewall configuration
- **Tabbed Configuration** - Organized settings for ID Server (hbbs) and Relay Server (hbbr)
- **Input Validation** - Validates paths, ports, and configuration values
- **i18n Ready** - Full translation support with POT template

## Architecture

```
luci-app-rustdesk-server/
├── Makefile                      # OpenWrt package build file
├── htdocs/luci-static/resources/view/rustdesk-server/
│   ├── general.js                # Main UI view (JavaScript)
│   └── logs.js                   # Log viewer view (JavaScript)
├── po/templates/
│   └── rustdesk-server.pot       # Translation template
└── root/usr/share/
    ├── luci/menu.d/luci-app-rustdesk-server.json  # Menu entry
    └── rpcd/
        ├── acl.d/luci-app-rustdesk-server.json    # ACL permissions
        └── ucode/rustdesk-server.uc               # RPC backend
```

The server binaries, default configuration, procd init script, launch wrappers, and sysupgrade keep list are provided by the `rustdesk-server` package in the OpenWrt packages feed (`net/rustdesk-server`).

## Requirements

### OpenWrt Dependencies
- OpenWrt 23.05 or later with LuCI installed
- `luci-base` - LuCI core framework
- `rpcd` - RPC daemon
- `rpcd-mod-ucode` - ucode support for rpcd
- `rustdesk-server` - Server integration and binaries, installed automatically as a dependency of this package

The `rustdesk-server` package pulls in `rustdesk-server-hbbs` and `rustdesk-server-hbbr`, which provide the `hbbs` and `hbbr` binaries built from source. An optional `rustdesk-server-utils` package provides the `rustdesk-utils` command line utility.

## Installation

### From OpenWrt Package Repository
```bash
opkg update
opkg install luci-app-rustdesk-server
```

### From Source (Development)
```bash
# Clone the LuCI repository
git clone https://github.com/openwrt/luci.git
cd luci

# Build the package
make package/luci-app-rustdesk-server/compile
```

The `rustdesk-server` package is built from the packages feed (`net/rustdesk-server`).

### Manual Installation (Development)
1. Ensure `rustdesk-server` (plus `rustdesk-server-hbbs` and `rustdesk-server-hbbr`) is installed on the device.
2. Copy the LuCI application files to your OpenWrt device:
   ```bash
   # Copy htdocs to /www
   cp -r htdocs/luci-static /www/

   # Copy root files (menu, ACL and RPC backend)
   cp -r root/usr/share/* /usr/share/
   ```
3. Reload rpcd to register the new RPC methods:
   ```bash
   /etc/init.d/rpcd reload
   ```
4. Clear LuCI cache:
   ```bash
   rm -rf /tmp/luci-*
   ```
5. Access the interface at: **Services → RustDesk Server**

## Configuration

### Binary Location
The `hbbs` and `hbbr` binaries are installed by `rustdesk-server-hbbs` and `rustdesk-server-hbbr` in `/usr/bin`. The init script launches them through `/usr/libexec/rustdesk-hbbs` and `/usr/libexec/rustdesk-hbbr`, which change the working directory to `/etc/rustdesk` before executing the binaries.

### Firewall Configuration
Firewall rules must be configured manually in **Network → Firewall → Traffic Rules**. The application displays the required ports in the Service Status section.

The standard RustDesk port layout is:

| Port | Protocol | Service | Calculation |
|------|----------|---------|-------------|
| HBBS-1 | TCP | NAT type test | server_port - 1 |
| HBBS | TCP/UDP | ID server / Hole punching | server_port |
| HBBS+2 | TCP | Web client support | server_port + 2 |
| HBBR | TCP | Relay server | relay_port |
| HBBR+2 | TCP | Web client support | relay_port + 2 |

**Example:** With default ports (`server_port=21116` and `relay_port=21117`):
- TCP ports: 21115, 21116, 21117, 21118, 21119
- UDP port: 21116

### Logging
Enable logging in General settings to write service output to `/var/log/rustdesk-server.log`. View logs in real-time using the Logs tab.

### Database Location
The database is stored in `/tmp/rustdesk_db_v2.sqlite3`. This is a non-persistent location and will be cleared on reboot. This is intentional for embedded systems like OpenWrt where persistent storage may be limited.

## Client Configuration

After starting the service:

1. Go to the LuCI interface and note your router's IP address
2. Copy the **Public Key** from the Service Status section
3. In RustDesk client settings, configure:
   - **ID Server**: Your router's IP:21116 (or custom port if configured)
   - **Relay Server**: Your router's IP:21117 (or custom port if configured)
   - **Key**: The public key from step 2

## UCI Configuration Reference

The configuration is stored in `/etc/config/rustdesk-server`:

```uci
config rustdesk-server
    option enabled '1'              # Enable ID server (hbbs)
    option enabled_relay '1'        # Enable Relay server (hbbr)

    # HBBS options
    option server_port '21116'      # ID server port
    option server_key ''            # Custom key (optional)

    # HBBR options
    option relay_port '21117'       # Relay server port

    # Environment variables
    option server_env_rust_log 'info'
```

## Files

| Path | Package | Description |
|------|---------|-------------|
| `/etc/config/rustdesk-server` | `rustdesk-server` | UCI configuration file |
| `/etc/init.d/rustdesk-server` | `rustdesk-server` | procd init script |
| `/etc/uci-defaults/50-rustdesk-server` | `rustdesk-server` | First-run setup |
| `/lib/upgrade/keep.d/rustdesk-server` | `rustdesk-server` | Sysupgrade keep list for `/etc/rustdesk` |
| `/usr/libexec/rustdesk-hbbs` | `rustdesk-server` | Launch wrapper for hbbs |
| `/usr/libexec/rustdesk-hbbr` | `rustdesk-server` | Launch wrapper for hbbr |
| `/usr/bin/hbbs` | `rustdesk-server-hbbs` | RustDesk ID/rendezvous server |
| `/usr/bin/hbbr` | `rustdesk-server-hbbr` | RustDesk relay server |
| `/usr/bin/rustdesk-utils` | `rustdesk-server-utils` | Optional command line utility |
| `/etc/rustdesk/` | `rustdesk-server` | Key storage directory |
| `/etc/rustdesk/id_ed25519.pub` | `rustdesk-server` | Public key (auto-generated) |
| `/var/log/rustdesk-server.log` | `rustdesk-server` | Service log file (when enabled) |
| `/usr/share/rpcd/ucode/rustdesk-server.uc` | `luci-app-rustdesk-server` | RPC backend |
| `/usr/share/luci/menu.d/luci-app-rustdesk-server.json` | `luci-app-rustdesk-server` | Menu entry |
| `/usr/share/rpcd/acl.d/luci-app-rustdesk-server.json` | `luci-app-rustdesk-server` | ACL permissions |

## Troubleshooting

### Service won't start
1. **Check packages are installed:**
   ```bash
   opkg list-installed | grep rustdesk-server
   ```
2. **Check binaries exist:**
   ```bash
   ls -la /usr/bin/hbbs /usr/bin/hbbr
   ```
3. **Check system log:**
   ```bash
   logread | grep rustdesk-server
   ```
4. **Verify at least one server is enabled** in the configuration

### Key not generated
The public key (`id_ed25519.pub`) is generated automatically when HBBS starts for the first time. If missing:
1. Ensure the key directory exists: `mkdir -p /etc/rustdesk`
2. Start the service and wait a few seconds
3. Check if key was created: `cat /etc/rustdesk/id_ed25519.pub`

### Firewall / Connection issues
1. Verify firewall rules are configured in **Network → Firewall → Traffic Rules**
2. Check that required ports are open (TCP: 21115-21119, UDP: 21116)
3. Reload firewall:
   ```bash
   /etc/init.d/firewall reload
   ```
4. Verify the service is running:
   ```bash
   pidof hbbs hbbr
   ```
5. Check if ports are listening:
   ```bash
   netstat -tlnp | grep -E '2111[5-9]'
   ```
6. Test connectivity from client:
   ```bash
   nc -zv <router-ip> 21116
   ```

### RPC errors in browser console
1. Reload rpcd:
   ```bash
   /etc/init.d/rpcd reload
   ```
2. Clear LuCI cache:
   ```bash
   rm -rf /tmp/luci-*
   ```

## Development

### Building Translations
```bash
# Scan for translatable strings
./build/i18n-scan.pl applications/luci-app-rustdesk-server > applications/luci-app-rustdesk-server/po/templates/rustdesk-server.pot
```

Leave the existing `.po` files alone. They are translated on Weblate, see [Translations](../../CONTRIBUTING.md#translations).

### Testing Changes
1. Make changes to files
2. Copy to device and reload rpcd
3. Clear browser cache and LuCI cache
4. Refresh the page

## Security Considerations

### Frontend Validation (JavaScript)
All user inputs are validated before being saved to UCI configuration:

| Field Type | Validation |
|------------|------------|
| Ports | Numeric only, range 1-65535, supports ranges and comma-separated lists |
| CIDR masks | Strict IP/prefix format validation |
| Keys | Alphanumeric and base64 characters only (`A-Za-z0-9+/=`) |
| URLs | Must start with `http://` or `https://`, no shell metacharacters |
| Paths | Must start with `/`, no shell metacharacters (`;|&$\`(){}[]<>'"\\!`) |
| Server lists | Alphanumeric, dots, colons, commas, hyphens, underscores only |
| Numeric fields | Use LuCI's built-in `uinteger` datatype |

### RPC Backend Validation (ucode)
The RPC backend (`rustdesk-server.uc`) validates:
- `service_action`: Whitelist of allowed actions (`start`, `stop`, `restart`, `reload`, `enable`, `disable`)
- `get_log` lines parameter: Clamped to range 10-1000
