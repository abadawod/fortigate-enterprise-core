# Break & Fix

## 1. Disabled firewall policy
- **Break:** disabled the policy.
- **Symptom:** traffic stopped.
- **Investigation:** Policy Lookup.
- **Fix:** re-enabled the policy.
- **Evidence:** screenshots 57-61

## 2. IPsec DH group mismatch
- **Break:** set a wrong DH group.
- **Symptom:** the tunnel went down.
- **Investigation:** IKE debug.
- **Fix:** matched the DH group on both sides.
- **Evidence:** screenshots 62-66

## 3. SNMP blocked by trusted hosts
- **Symptom:** Zabbix stopped receiving SNMP data after hardening.
- **Investigation:** packet sniffer.
- **Cause:** the admin trusted hosts did not include the Zabbix server.
- **Fix:** added 10.0.0.30/32 as a trusted host.
- **Evidence:** screenshots 67-71
