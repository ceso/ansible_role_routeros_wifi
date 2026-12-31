<!-- roles/ansible_role_routeros_wifi/README.md -->

# ansible_role_routeros_wifi

[![Molecule](https://github.com/ceso/ansible_role_routeros_wifi/actions/workflows/molecule.yml/badge.svg)](https://github.com/ceso/ansible_role_routeros_wifi/actions/workflows/molecule.yml)

Configures the radios, SSIDs and the bridge of an access point, with the `wireless` package or the newer `wifi-qcom` packages.

# Requirements

- RouterOS 7.24 or later
- The collections in `requirements.yml` and the Python packages in `requirements.txt`

# Role variables

The lists take RouterOS entries, with the option names of RouterOS. Client isolation (`default-forwarding`, `client-isolation`) VLAN filtering of the bridge and `hw` of its ports are always on, WPS and PMKID are always off, and the encryption is always WPA2 with AES (`wireless`) or WPA3 with AES (`wifi`, a client without WPA3 can't connect); none of them is set in the lists. The first SSID of a radio is set on the radio, every other one on a virtual interface named `WLAN_<NAME>`. With several SSIDs each needs `vlan-mode: "use-tag"` and its `vlan-id`; a single one without a tag has `vlan-mode: "no-tag"`.

Exactly one of `routeros_wireless_radios` (`wireless` package) and `routeros_wifi_radios` (`wifi-qcom` packages) has radios: the filled list decides which package is configured. The other one is skipped and nothing of it is removed.

| Name | Description | Default |
|------|-------------|---------|
| `routeros_wifi_configure_dhcp_snooping` | DHCP snooping on the bridge `BR_WIFI`: DHCP server replies are dropped on every port without `trusted: true` | `true` |
| `routeros_wifi_management_ports` | MGMT and LocalOOB ports, required, refused in the bridge | `[]` |
| `routeros_wifi_trunk_ports` | `/interface bridge port` of `BR_WIFI` with tagged frames: the port to the router with `trusted: true` and one per SSID with `use-tag`. The role sets `frame-types` and an unused `pvid` | `[]` |
| `routeros_wifi_access_ports` | `/interface bridge port` of `BR_WIFI` without tags, with their VLAN as `pvid`, for a single SSID with `no-tag`. The role sets `frame-types` | `[]` |
| `routeros_wifi_bridge_vlans` | `/interface bridge vlan` of `BR_WIFI`: the `tagged` and `untagged` ports of every VLAN | `[]` |

## wireless (legacy)

The `wireless` package.

| Name | Description | Default |
|------|-------------|---------|
| `routeros_wireless_security_profiles` | `/interface wireless security-profiles`: `name` (`<NAME>_SECURITY`) and `wpa2-pre-shared-key` | `[]` |
| `routeros_wireless_radios` | `/interface wireless`, `wlan1` and so on, with `channel-width`, `vlan-mode`, `default-authentication` and `hide-ssid` when on | `[]` |
| `routeros_wireless_virtual_interfaces` | `/interface wireless`, with a `master-interface`, `default-authentication` and `hide-ssid` | `[]` |

## wifi (new)

The `wifi-qcom` and `wifi-qcom-ac` packages.

| Name | Description | Default |
|------|-------------|---------|
| `routeros_wifi_security_profiles` | `/interface wifi security`: `name` (`<NAME>_SECURITY`) and `passphrase` | `[]` |
| `routeros_wifi_datapath_profiles` | `/interface wifi datapath`, named `<NAME>_DATAPATH` | `[]` |
| `routeros_wifi_configuration_profiles` | `/interface wifi configuration`, named `<NAME>_CONFIGURATION` | `[]` |
| `routeros_wifi_radios` | `/interface wifi`, `wifi1` and so on | `[]` |
| `routeros_wifi_virtual_interfaces` | `/interface wifi`, with a `master-interface` | `[]` |

```yaml
routeros_wifi_security_profiles:
  - name: "HOME_SECURITY"
    passphrase: "{{ wifi_passphrase_home }}"
routeros_wifi_datapath_profiles:
  - name: "HOME_DATAPATH"
routeros_wifi_configuration_profiles:
  - name: "HOME_CONFIGURATION"
    mode: "ap"
    ssid: "Home"
    country: "France"
    security: "HOME_SECURITY"
    datapath: "HOME_DATAPATH"
routeros_wifi_radios:
  - name: "wifi1"
    configuration: "HOME_CONFIGURATION"
    disabled: false
```

# Dependencies

None.

# Example Playbook

```yaml
- name: Configure RouterOS Wi-Fi
  hosts: access_points
  connection: local
  gather_facts: false
  module_defaults:
    group/community.routeros.api:
      hostname: "{{ ansible_host }}"
      username: "{{ api_username }}"
      password: "{{ api_password }}"
      tls: true
  roles:
    - role: ansible_role_routeros_wifi
      routeros_wireless_security_profiles:
        - name: "HOME_SECURITY"
          wpa2-pre-shared-key: "{{ wifi_passphrase_home }}"
      routeros_wireless_radios:
        - default-name: "wlan1"
          name: "wlan1"
          mode: "ap-bridge"
          band: "2ghz-g/n"
          channel-width: "20mhz"
          country: "france"
          ssid: "Home"
          security-profile: "HOME_SECURITY"
          vlan-mode: "no-tag"
          default-authentication: true
          hide-ssid: false
          disabled: false
      routeros_wifi_management_ports: ["ether3", "ether4"]
      routeros_wifi_access_ports:
        - interface: "ether1"
          bridge: "BR_WIFI"
          pvid: 20
          trusted: true
        - interface: "wlan1"
          bridge: "BR_WIFI"
          pvid: 20
          trusted: false
      routeros_wifi_bridge_vlans:
        - bridge: "BR_WIFI"
          vlan-ids: 20
          tagged: ""
          untagged: "ether1,wlan1"
```

# Tags

`wifi`, `interface_wireless`, `interface_wifi`, `bridge`.

After deleting an SSID run the whole role: `interface_wireless` or `interface_wifi` alone leaves its bridge port behind.

# License

MIT

<!-- eof -->
