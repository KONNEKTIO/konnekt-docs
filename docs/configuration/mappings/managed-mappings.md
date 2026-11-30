# Managed mappings

{% hint style="info" %}
This policy is applicable to version 2.0 and above
{% endhint %}

## Policy description

By using the feature Managed Mappings (policy name `"Sharepoint Sites"`), you can map specific SharePoint sites and libraries to your KONNEKT. You can additionally define drive letters to those mappings.

{% hint style="info" %}
If enabled, this setting will map drives regardless of a users permissions.&#x20;
{% endhint %}

To add mappings, go to the policy and click on **Show...**

![](<../../.gitbook/assets/2021-08-18 09_44_27-192.168.2.50 - Remote Desktop Connection.png>)

![](<../../.gitbook/assets/2022-08-19 11_17_20-LabServer ‎- Remotedesktop.png>)

{% hint style="info" %}
Using this policy for drive-letter mapping will always map the default document library as root.

To map all libraries of one site you need to map the site and enable the policy [AddAllSharePointLibraries](auto-mapping.md#map-all-document-libraries). KONNEKT 3.0 always maps all libraries.

If you specify a library in the URL, only this library will be directly mapped.&#x20;

This policy does not support folder mapping. To map a folder, use [Smart mappings](smart-mappings.md) (KONNEKT 3.0) or **net use** as described in [Assign drive letters to other folders](#assign-drive-letters-to-other-folders-using-net-use).
{% endhint %}

{% hint style="warning" %}
SharePoint **Subsites** are **currently not supported** with KONNEKT Managed Mappings. Please use Auto Mapping to use Subsites with KONNEKT, instead.

Please also note [Microsoft's recommendations regarding subsites](https://learn.microsoft.com/en-us/office365/servicedescriptions/sharepoint-online-service-description/sharepoint-online-limits#subsites), as subsites have limited scalability and can cause performance issues.
{% endhint %}

## **Policy definition**

**Policy name:** `Sharepoint Sites`&#x20;

**Syntax of site definition:**&#x20;

```
<sharepoint-url>[|<Name>[|<DriveLetter>[|<TenantName>[|<Favorite>]]]]
```

* <mark style="background-color:blue;">`<sharepoint-url>:`</mark> Your sharepoint site/library URL. Must be URL encoded (e.g. Spaces are represented by `%20`).\
  If you are mapping your root site (requires KONNEKT 2.7.0 or newer), please make sure to have a slash at the end of the <mark style="background-color:blue;">`<sharepoint-url>`</mark> .  Example:\
  Your root site: `https://contoso.sharepoint.com`\
  The Managed Mapping should look like this: `https://contoso.sharepoint.com/|RootSite|R:`
* `<Name>:` Name you choose for the mapped site. This name must be unique for each mapping.\
  _&#x6F;ptional => value may be empty_
* `<DriveLetter>:` Drive letter for drive mapping.\
  _&#x6F;ptional => value may be empty_
* `<TenantName>:` Microsoft 365 tenant name for the corresponding account that must be used to access this site. (\<TenantName>.onmicrosoft.com).\
  _&#x6F;ptional => value may be empty_
* `<Favorite>:` Indicate if mapping shall be a KONNEKT favorite. You must run KONNEKT 2.2.1 or newer for this feature to work properly.\
  Possible values:\
  \- `FALSE` (default)\
  \- `TRUE`\
  _&#x6F;ptional => value may be empty_

**Site mapping result:**

![](<../../.gitbook/assets/2021-08-19 10_10_40-192.168.2.50 - Remote Desktop Connection (2).png>)

**Drive mapping result:**

![](<../../.gitbook/assets/2021-08-19 10_20_06-192.168.2.50 - Remote Desktop Connection.png>)

## **Examples**

#### All libraries of a site

```
https://mytenant.sharepoint.com/sites/mysite
```

This will map the **default document library** of this site. The drive will be labeled as "mysite"

{% hint style="info" %}
To map all libraries you need to enable the policy [AddAllSharePointLibraries](auto-mapping.md#map-all-document-libraries)
{% endhint %}

#### Dedicated library of a site

```
https://mytenant.sharepoint.com/sites/mysite/Shared%20Documents|MySite Docs
```

This will add the "shared documents" library of the site "mysite". The Drive will be labeled "MySite Docs".

#### Assign a drive letter

```
https://mytenant.sharepoint.com/sites/mysite/Shared%20Documents|MySite Docs|M:
```

This will add the "shared documents" library of the site "mysite". The Drive will be labeled "MySite Docs". The network path will be mapped to drive M.

#### Map foreign tenant

```
https://foreignTenant.sharepoint.com/sites/mysite||X:|ForeignTenant
```

This will add all document libraries of the site "mysite", from the tenant "ForeignTenant.onmicrosoft.com". The network path will be mapped to drive X.&#x20;

The user must have an account configured in KONNEKT, that belongs to Microsoft Entra ID in the tenant "ForeignTenant".

#### Make mapping a KONNEKT favorite

```
https://mytenant.sharepoint.com/sites/mysite/Shared%20Documents|MySite Docs|||TRUE
```

This will add the "shared documents" library of the site "mysite". The Drive will be labeled "MySite Docs". It will be added as KONNEKT favorite.

## Drive letters

KONNEKT connects drive letters in four ways:

| Content | How to assign the letter |
|---|---|
| The user's OneDrive | The **Connect drive** policy, see [Drive letter for OneDrive](#drive-letter-for-onedrive). Default `H:` |
| A SharePoint site or document library | The `<DriveLetter>` field of a Managed mapping, see [Policy definition](#policy-definition) |
| A Smart mappings drive | The `drive-letter` key, see [Smart mappings](smart-mappings.md#drive-keys) |
| Any other KONNEKT folder | `net use`, see [Assign drive letters to other folders](#assign-drive-letters-to-other-folders-using-net-use) |

### Drive letter for OneDrive

KONNEKT connects the user's OneDrive to `H:` by default. Without a policy, users can change the letter in the Preferences menu, see [Change your OneDrive drive letter](../../usage/change-onedrive-drive-letter.md). With the **Connect drive** policy you set the letter for everyone and lock the setting.

{% hint style="info" %}
After applying the policy, restarting the machine is required.
{% endhint %}

#### KONNEKT 2.6.0 and newer

| Policy setting | Value | Behavior |
|---|---|---|
| Not configured | N/A | KONNEKT connects OneDrive to `H:`. The user can change the letter in the Preferences menu |
| Disabled | N/A | KONNEKT connects OneDrive to no drive letter. The user can't change the setting |
| Enabled | `<drive-letter>:`, for example `H:` | KONNEKT connects OneDrive to the configured letter. The user can't change the setting |

#### KONNEKT older than 2.6.0

| Policy setting | Value | Behavior |
|---|---|---|
| Not configured | N/A | KONNEKT connects OneDrive to `H:`. The user can change the letter in the Preferences menu |
| Disabled | N/A | KONNEKT still connects the default letter. To connect no letter, enable the policy and set **Drive** under **Options** to **Disabled**. The user can't change the setting |
| Enabled | `Disabled` | KONNEKT connects OneDrive to no drive letter. The user can't change the setting |
| Enabled | `<drive-letter>:`, for example `H:` | KONNEKT connects OneDrive to the configured letter. The user can't change the setting |

#### Registry values

**Path:** `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\GlueckKanja\Konnekt`

* **Value name:** `ConnectDrivePolicy`
* **Value type:** `REG_DWORD`
* **Valid values:** 1 = assign the letter in `ConnectDrive`, 2 = no drive letter (requires KONNEKT 2.6.0 or newer)
* **Default:** Not set

The drive letter itself:

* **Value name:** `ConnectDrive`
* **Value type:** `REG_SZ`
* **Valid values:** `F:` to `Z:`
* **Default:** `H:`

### Assign drive letters to other folders using "net use"

{% hint style="warning" %}
`net use` is a Windows command, not a KONNEKT mapping. We always recommend connecting drive letters with KONNEKT's mappings instead: [Managed mappings](#policy-definition) or [Smart mappings](smart-mappings.md).
{% endhint %}

To connect a drive letter to any KONNEKT folder, run `net use` as the user. Run the command prompt without admin rights to avoid connection errors for normal users.

```
net use <DRIVE-LETTER>: <KONNEKT-UNC-PATH> [/PERSISTENT:{YES | NO}]
```

To get the UNC path, open the folder in File Explorer and copy it from the address bar. Put the path in quotes if a folder name contains spaces:

```
net use P: "\\OneDrive-contoso\Project Site\Reports 2026" /PERSISTENT:YES
```

For all options, see [Microsoft's net use reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/gg651155(v=ws.11)), or run:

```
net use /?
```

![Command prompt running net use to connect a KONNEKT folder to a drive letter](../../.gitbook/assets/AssignDriveLetter.png)

![File Explorer showing the KONNEKT folder as a network drive](<../../.gitbook/assets/2022-08-02 16_22_46-Window.png>)

## **There are several ways to apply the policy**

1. via GPO, see [settings via GPO](../management-options/settings-via-gpo.md)
2. pushing policies via Intune, see [settings for Intune Managed Devices](../management-options/setting-for-intune-managed-devices-1/)
3. manually by adding the key in the registry under machine or user registry settings

{% hint style="warning" %}
We highly recommend to use 1. or 2., since this policy has several components.
{% endhint %}

## Manual setting in registry

{% hint style="info" %}
You do not need this, if you use GPO or Intune management.
{% endhint %}

The policy consists of two components in the registry:

1. **Value** (activate the feature)
2. **Key with value per mapping** (describe every single mapping)

#### **1. Value**

* **Value name:** `SharepointSites`
* **Value type:** `REG_DWORD`
* **Value data:** `1` (to activate the feature)
* Value **stored** in:
  * `HKEY_CURRENT_USER\SOFTWARE\Policies\GlueckKanja\Konnekt`\
    or
  * `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\GlueckKanja\Konnekt`

#### **2. Key with value per mapping**

* **Key name:** `SharepointSites`
* Key **stored** in:
  * `HKEY_CURRENT_USER\SOFTWARE\Policies\GlueckKanja\Konnekt`\
    or
  * `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\GlueckKanja\Konnekt`

Under this key, one value/data entry has to be generated per mapping:

* **Value name:** equals Value data
* **Value type:** `REG_SZ`
* **Value data:** see [Policy definition](managed-mappings.md#policy-definition).
* Value **stored** in:
  * `HKEY_CURRENT_USER\SOFTWARE\Policies\GlueckKanja\Konnekt\SharepointSites`\
    or
  * `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\GlueckKanja\Konnekt\SharepointSites`
