## UniFi Control — Configuration

UniFi Control integrates UniFi Network devices and settings with IoX for monitoring and automation.

### Required Configuration

Enter these Custom Parameters on the plugin Configuration page:

| Parameter | Description |
|---|---|
| `host` | IP address or hostname of your UniFi console or gateway |
| `username` | Username of a local UniFi account |
| `password` | Password for that account |

Use a dedicated local UniFi account with appropriate permissions.

### Supported Features

- Enable and disable UniFi Traffic Routes
- Enable and disable Wi-Fi SSIDs
- Monitor and control selected clients in the IoX client group
- Monitor switch port connections and link speeds
- Monitor and control PoE ports, including power cycling
- Enable and disable user-created firewall policies

### Applying Changes

Save your Custom Parameters and restart the plugin to apply connection changes.

### Additional Information

See the [UniFi Control README](https://github.com/lovintexas/udi-unifi-traffic-routes) for detailed setup instructions, permissions, and troubleshooting.
