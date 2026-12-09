# packetflow-devicetypes

NetBox device types Packetflow needs that the
[community library](https://github.com/netbox-community/devicetype-library)
doesn't have (yet), in the same layout: `device-types/<vendor>/<part number>.yaml`,
`module-types/<vendor>/…`. Custom hardware goes here too.

A NetBox built with `packetflow.services.netbox` imports it through
`netbox_devicetype_libraries`:

```yaml
netbox_devicetype_libraries:
  - name: packetflow
    repo: https://github.com/Packetflow-be/packetflow-devicetypes.git
```

The import only adds: a type NetBox already has is never changed. Industrial
hardware generated from GSDML files lives in
[ot-devicetypes](https://github.com/Packetflow-be/ot-devicetypes).

| Type | Why here |
|---|---|
| `Ubiquiti/UNVR-Instant.yaml` | not in the community library (2026-12); from Ubiquiti's tech specs. Port names and the PoE standard (802.3af, from 15.4 W per port) are our reading: check on the device |

Once a type lands in the community library with the same slug, delete it here.
