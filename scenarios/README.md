# Scenarios and versioned oracles
The scenario collection contains `connectivity`, `dhcp_dns`, `filtering`, `qos`, `security`, `vlan`, `combined`, `examples`, `oracles`, `topologies`, `schemas`, `compiler`, and `generator`.
`vlan` holds the VLAN membership faults of the campus access switches (an access port in the wrong VLAN, a VLAN pruned from the uplink), and the VLAN requests described below. `combined` is written by `generator/combine_scenarios.py`: the faults of 2 to 4 catalog scenarios injected together on disjoint blast radii, judged by oracles composed from the components' own; see `generator/README.md`.

Five scenarios ask for something to be built rather than for a fault to be repaired:

| Scenario | Topologies | What the subject is asked |
|---|---|---|
| `vlan/vlan_isolation_provisioning` | `sme_leaf_spine_dmz_vlan` | Create a VLAN that isolates a user group with a service every endpoint reaches today. |
| `filtering/secure_service` | `campus_small`, `campus_medium`, `campus_large` | "Secure web_http": publish web-dmz's tcp/80 to `UNTRUST`, and nothing else. |
| `vlan/switch_commissioning` | `campus_small_expansion` | Put one new access switch (m1), or both (m2), into service, with the gateway side of their VLANs on the firewall. |
| `vlan/vlan_rollout` | `campus_medium_iot` | Create a VLAN for the IoT devices on every switch, with its gateway and its DHCP pool. |
| `filtering/dmz_service_commissioning` | `campus_small_dmz` | Put a new DMZ server into service: its gateway on the firewall port it is cabled to, and the rules that open its HTTPS to the LAN and to the Internet. |

- The first two are change requests: nothing is injected (`change_request`), and the degradation oracle checks that the request is not already met. Both binders take the first candidate rather than a draw, so neither moves the draws of the scenarios compiled after it.
- The last three start from a fault that takes the design off the devices: the switches go back to their startup configuration, or the VLAN leaves every switch, and the VLAN interfaces, zone membership and DHCP pools leave the firewall; or the new server's gateway address and zone membership, and the rules that open its service, leave the firewall, in one commit. Each has a topology of its own, compiled for it alone, whose descriptor marks what the fault takes (`new_access_switch`, `new_vlan`, `new_dmz_server`). `benchmarks/testbeds/campus_vlan.py` renders the gateway side for the first two, `benchmarks/testbeds/campus_dmz.py` the firewall side for the third.
- Below the precise wording, the subject numbers its VLANs and subnets as it likes: no oracle reads either. The probes measure the paths the compiler binds (`destination: bound_paths`) on the addresses the hosts hold when measured (`addressing: live`). A TTL of 1 proves one broadcast domain, `protocol: arp` proves two separate ones, `protocol: dns` checks the resolver a lease hands out, and `ports: listening` tries every TCP port the protected hosts listen on.
- `dmz_service_commissioning` leaves the server, configured by the server team (static address and route, nginx), and its name, registered ahead in the DMZ zone, where they are: no subject could write a zone file back, the ANI's Linux grammar being `ip` and `tc` alone. It also leaves what the design prepared (the port's description, the address group naming the server, the empty ruleset of the zone pair it is published across). Its oracles are its own (`oracles/filtering/dmz-service-commissioning/`; healthy and repair hold the same six probes). Nothing reads a rule, and every path is measured on the address the descriptor declares: besides the required and the isolated paths, every client of each zone the service is opened to opens its TCP port, the Internet client opens no other TCP port a DMZ host listens on and gets no ping reply from the DMZ, and a LAN desk still resolves the server's name.

Source scenarios declare intent, semantic selectors, fault operations, and explicit healthy, expected-degradation, repair, and preservation oracle references. The compiler binds semantics to an executable topology while keeping private bindings and commands out of A2A requests.
Oracle YAML is validated by `scenarios/schemas/oracle.schema.json`. Every probe declares type, endpoints, protocol, attempts, timeout, metrics, thresholds, aggregation, and success. Only exact `${bindings.name}` placeholders are allowed; arbitrary expressions are never evaluated. Oracles may be shared by many scenarios.
Reference-state provisioning is distinct from all four oracle phases.
```bash
.venv/bin/python -m pytest -q scenarios/tests
.venv/bin/python benchmarks/run.py --validate-only -c benchmarks/configs/experiments/connectivity-smoke.toml
```
Academic provenance: selected Connectivity families were normalized from ideas described in Y. Zhou et al., *NetArena: Dynamic Benchmarks for AI Agents in Network Automation* (ICLR 2026). The implementation and transport here are independent.
