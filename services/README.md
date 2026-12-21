# Gateways and scheduled tasks

| Service | Responsibility | Source |
| :--- | :--- | :--- |
| Staff app | Forward requests to the configured origin and reject cross-origin writes. | [Gateway](gateways/operations/worker.mjs) · [Tests](gateways/operations/worker.test.mjs) |
| Timekeeping dashboard | Route requests for the dashboard and its assets. | [Gateway](gateways/office/worker.mjs) · [Tests](gateways/office/worker.test.mjs) |
| Digital menu | Forward menu requests and reject cross-origin writes. | [Gateway](gateways/menu/worker.mjs) · [Tests](gateways/menu/worker.test.mjs) |
| Scheduler | Use a server timer to call the staff app’s authenticated `/api/tick` endpoint for pending tasks. | [Durable Object](scheduler/worker.ts) · [Local configuration](scheduler/wrangler.local.json) |

The gateways use placeholder origins. The local scheduler configuration has no production triggers. The staff app’s [integrations](../apps/operations/integrations/) handle text messages and push notifications. Outbound delivery is disabled by default in the public version.

## Gateway tests

Run the request and response checks from the repository root.

```sh
node --test "services/gateways/*/*.test.mjs"
```
