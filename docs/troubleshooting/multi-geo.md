# Multi-Geo

This article helps when your tenant uses [OneDrive and SharePoint Online Multi-Geo](https://learn.microsoft.com/en-us/microsoft-365/enterprise/multi-geo-capabilities-in-onedrive-and-sharepoint-online-in-microsoft-365) and sites stored in a satellite geo location are missing in KONNEKT.

## Symptom

Sites and OneDrive libraries from your central location appear in KONNEKT. Sites stored in a satellite geo location are missing.

## Cause

Multi-Geo support is always on in KONNEKT 2.3 or newer. KONNEKT 2.1 and 2.2 support Multi-Geo only when the **Multi-Geo Sharepoint support** policy is enabled. KONNEKT older than 2.1 doesn't support Multi-Geo.

## Resolution

Update the clients to the current KONNEKT version, see [Software updates](../installation/software-updates.md). KONNEKT 2.3 or newer ignores the policy, so you don't need to set it.

If you can't update yet, enable the policy on clients with KONNEKT 2.1 or 2.2.

**Policy name:** `Multi-Geo Sharepoint support`

**Path:** `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\GlueckKanja\Konnekt`

* **Value name:** `SharepointMultiGeo`
* **Value type:** `REG_DWORD`
* **Valid values:** `1` = Multi-Geo on, `0` = Multi-Geo off
* **Default:** Not set (Multi-Geo off)

Set the policy with Group Policy or Intune, see [Management options](../configuration/management-options/README.md).

## Still not working?

If sites are still missing with KONNEKT 2.3 or newer, the cause is not Multi-Geo. See [Some sites or libraries do not appear in KONNEKT](causes-of-missing-content/some-sites-or-libraries-do-not-appear-in-konnekt.md), or contact [Support](../support.md).

## Related pages

- [Mappings](../configuration/mappings/README.md)
- [Auto mapping](../configuration/mappings/auto-mapping.md)
