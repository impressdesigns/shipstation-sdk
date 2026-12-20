# ShipStation SDK

A typed Python client for the [ShipStation API](https://docs.shipstation.com/) (v2): shipments, labels, carriers, tags, webhooks and tracking.

```sh
uv add idi-shipstation-sdk
```

```python
from shipstation_sdk import ShipStationClient

shipstation = ShipStationClient(api_key="your-api-key")
for shipment in shipstation.iter_shipments():
    print(shipment.shipment_id, shipment.shipment_status)
```

Documentation: https://impressdesigns.github.io/shipstation-sdk/

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) covers setup, pull requests and releases; [AGENTS.md](AGENTS.md) holds the checks, invariants and layout.
