# Test Results

| Test | Source | Destination | Expected | Result |
|---|---|---|---|---|
| Gateway ping | PC-MGT-1 | 192.168.10.1 | Success | ✅ |
| Gateway ping | PC-STAFF-1 | 192.168.20.1 | Success | ✅ |
| Gateway ping | PC-GUEST-1 | 192.168.30.1 | Success | ✅ |
| Same VLAN | PC-MGT-1 | PC-MGT-2 | Success | ✅ |
| Inter-VLAN | PC-MGT-1 | PC-STAFF-1 | Success | ✅ |
| Inter-VLAN | PC-MGT-1 | PC-GUEST-1 | Success | ✅ |
| Inter-VLAN | PC-GUEST-1 | PC-MGT-1 | Success | ✅ |
| Inter-VLAN | PC-GUEST-1 | PC-STAFF-1 | Success | ✅ |
