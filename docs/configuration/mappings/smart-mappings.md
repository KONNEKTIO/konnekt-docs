# Smart mappings

Smart mappings let you build your own network drives from one policy. A single drive can combine SharePoint sites, document libraries and folders, sets of sites selected by a filter, UNC paths, and local folders. This page explains how Smart mappings work, how to deploy them, and every key of the definition.

{% hint style="info" %}
Available in KONNEKT 3.0.0 or newer. 3.0.0 is currently a public beta.
{% endhint %}

## How Smart mappings work

You describe each drive in YAML. KONNEKT reads the definition from the **Smart Mappings** policy and shows each drive as a network share in File Explorer:

```yaml
Projects:
  drive-letter: "P:"
  mappings:
    /Finance: https://contoso.sharepoint.com/sites/Finance/Shared%20Documents
    /Marketing: https://contoso.sharepoint.com/sites/Marketing
```

This definition creates the share `\\konnekt\Projects` with two folders, `Finance` and `Marketing`, and connects it to drive `P:`. `Finance` shows the content of one document library. `Marketing` shows all document libraries of the site.

A target can be a SharePoint site, document library, or folder (sharing links work), a UNC path, a local path, or a SharePoint collection: a set of sites that KONNEKT selects with a search query and filters. For how Smart mappings compare with auto-mapping and Managed mappings, see [Mappings](README.md).

## Limits

- Smart mappings are available on Windows only. KONNEKT for macOS 3.0.0 doesn't apply the policy.
- A SharePoint target in a foreign tenant needs `account`. Without it, KONNEKT uses the account that matches the tenant in the URL, and falls back to the first account.
- The Group Policy editor doesn't accept empty lines in the definition. Use a comment line (`#`) to separate blocks.
- YAML doesn't allow tabs for indentation. Indent with spaces.
- The policy holds up to 1000 lines.

## Enable Smart mappings

### Prerequisites

- KONNEKT 3.0.0 or newer on the clients.
- The KONNEKT 3.0 ADMX and ADML files. The policy **Smart Mappings** is in the category **Testing**. Download the files from [Management options](../management-options/README.md#admx-adml-files).
- Your definition, checked with a YAML validator.

{% hint style="warning" %}
One syntax error anywhere in the definition disables **all** Smart mappings, including the entries that are correct. File Explorer keeps showing the drives from the last valid definition, so the error is easy to miss. Check the log after every change, see [Verify the policy](#verify-the-policy).
{% endhint %}

### Group Policy

1. Copy `Konnekt.admx` and `Konnekt.adml` to your central store. For the ADMX basics, see [Microsoft's documentation](https://learn.microsoft.com/en-us/troubleshoot/windows-client/group-policy/create-and-manage-central-store).
2. Open the Group Policy object in the Group Policy Management Editor.
3. Go to **Computer Configuration** or **User Configuration** > **Policies** > **Administrative Templates** > **Konnekt** > **Testing**.
4. Open **Smart Mappings** and select **Enabled**.
5. Under **Enter Smart Mappings definition**, select **Show** and paste your definition. Remove all empty lines.
6. Select **OK**.

If the policy is set for both the computer and the user, the computer policy wins.

### Microsoft Intune

Intune uses the same ADMX and ADML files as Group Policy. Import them and set **Smart Mappings** in an imported administrative templates profile, as described in [Settings for Intune-managed devices](../management-options/setting-for-intune-managed-devices/README.md). Enter the definition in the multi-line text field without empty lines.

### Registry values

The policy writes two values. You don't need to set them by hand if you use Group Policy or Intune.

**Path:** `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\GlueckKanja\Konnekt`

| Value name | Value type | Valid values | Default |
|---|---|---|---|
| `ReparseVolumes` | `REG_DWORD` | `1` = enabled, `0` = disabled | Not set (disabled) |
| `ReparseVolumeDefinitions` | `REG_MULTI_SZ` | The YAML definition, one line per string, no empty strings | Not set |

To set the values with a script, for example on a test machine, save the definition as a file and run:

```powershell
$path = 'HKLM:\SOFTWARE\Policies\GlueckKanja\Konnekt'
$lines = Get-Content -Path 'C:\Temp\smart-mappings.yaml' | Where-Object { $_.Trim() -ne '' }
New-Item -Path $path -Force | Out-Null
Set-ItemProperty -Path $path -Name 'ReparseVolumes' -Value 1 -Type DWord
Set-ItemProperty -Path $path -Name 'ReparseVolumeDefinitions' -Value $lines -Type MultiString
```

## Verify the policy

1. Restart KONNEKT on a test client so it reads the new definition.
2. Open the newest log file, `%LOCALAPPDATA%\KONNEKT\client.txt`.
3. Search for this line:

   ```
   Failed to read reparse volumes policy.
   ```

   If it appears, KONNEKT rejected the whole definition. The line before it names the line and column of the error. Fix the YAML and repeat from step 1.
4. In File Explorer, open `\\konnekt\<Name>` or `\\<host>\<share>` and check that every folder shows the expected content.

For more about the log files, see [Logging](../system-settings/logging.md).

## Structure

The definition is a YAML document. Each top-level entry is one drive:

```
<drive name>:
  drive-letter: "<letter>:"
  favorite: <true|false>
  account: <tenant>
  mappings:
    <path>: <target>
    <path>:
      type: SharePoint
      <collection options>
```

Only `mappings` is required. Put `mappings` last in each drive, after the other keys.

## Drive keys

| Key | Required | Values | Default | Description |
|---|---|---|---|---|
| Drive name | Yes | `Name` or `\host\share`, optionally ending in `$` | | `Name` is reachable as `\\konnekt\Name`. `\host\share` is reachable as `\\host\share`. A trailing `$` hides the drive |
| `drive-letter` | No | A drive letter with colon, in quotes, for example `"X:"` | No drive letter | Connects the drive to this letter |
| `favorite` | No | `true`, `false` | `false` | Shows the drive as a KONNEKT favorite in the File Explorer navigation pane |
| `account` | No | Tenant name, for example `contoso` | Account that matches the tenant of each URL, else the first account | The KONNEKT account used for the SharePoint targets of this drive. It's the `<tenant>` in the account's OneDrive path `\\OneDrive-<tenant>` |
| `mappings` | Yes | One `<path>: <target>` line per folder | | The content of the drive |

A SharePoint target in a foreign tenant needs `account`, because KONNEKT can't match that tenant to an account on its own. Set it to the KONNEKT account that has access to the site.

## Mapping paths

The key of each mapping line is the folder path inside the drive. Separate folder levels with `/`:

| Path | Result in `\\konnekt\Projects` |
|---|---|
| `/` | The target is the root of the drive |
| `/Finance` | Folder `Finance` |
| `/Company/Finance` | Folder `Finance` inside folder `Company` |
| `Archive (%USERNAME%)` | Folder named after the user, for example `Archive (alex)` |

Paths can contain spaces and environment variables.

## Mapping targets

| Target | Example | Result |
|---|---|---|
| SharePoint site | `https://contoso.sharepoint.com/sites/Marketing` | All document libraries of the site |
| SharePoint document library | `https://contoso.sharepoint.com/sites/Finance/Shared%20Documents` | The content of the library |
| SharePoint folder | `https://contoso.sharepoint.com/sites/Finance/Shared%20Documents/Reports` | The content of the folder |
| SharePoint sharing link | `https://contoso.sharepoint.com/:f:/r/sites/Finance/Shared%20Documents/Reports` | The folder the link points to |
| UNC path | `\\fileserver\projects` | The content of the share |
| Local path | `C:\Data` | The content of the local folder |
| SharePoint collection | `type: SharePoint` plus options | One folder per matching site or library, see [SharePoint collections](#sharepoint-collections) |

- Write SharePoint URLs URL-encoded: a space is `%20`.
- Targets can contain environment variables, for example `"%USERPROFILE%"` or `"%HOMEDRIVE%%HOMEPATH%"`.

## SharePoint collections

A collection maps a set of sites instead of one target. KONNEKT finds the sites with a SharePoint search query, filters them by name, and creates one folder per site or library.

```yaml
Teams:
  mappings:
    /Projects:
      type: SharePoint
      site-filter: "PRJ-(.*)"
      path-format: "%site1%/%library%"
```

| Key | Required | Values | Default | Description |
|---|---|---|---|---|
| `type` | Yes | `SharePoint` | | Marks the target as a collection |
| `query` | No | KQL query string | The query of the [Sharepoint Sites Query](auto-mapping.md#site-scope) policy, or its default | Selects the sites |
| `site-filter` | No | Regular expression | `.*` (all sites) | Keeps only sites whose name matches |
| `library-filter` | No | Regular expression | `.*` (all libraries) | Keeps only document libraries whose name matches |
| `path-format` | No | Template with the variables below | `/%site%/%library%` | Folder path of each library below the mapping path |

### Path format variables

| Variable | Value |
|---|---|
| `%site%` | Full site name |
| `%site1%`, `%site2%` | First and second capture group of `site-filter` |
| `%library%` | Full document library name |
| `%library1%`, `%library2%` | First and second capture group of `library-filter` |

With `site-filter: "PRJ-(.*)"` and `path-format: "%site1%/%library%"`, the site **PRJ-Apollo** appears as the folder `Apollo`, with one subfolder per document library. To group a part of the expression without creating a capture group, use `(?:...)`, for example `"(?:EXT)(?: -)? (.*)"`.

### Query examples

The query uses the Keyword Query Language (KQL). For the syntax, see [Microsoft's KQL reference](https://learn.microsoft.com/en-us/sharepoint/dev/general-development/keyword-query-language-kql-syntax-reference).

| Sites | Query |
|---|---|
| Communication sites | `(webtemplate:SITEPAGEPUBLISHING) AND (contentclass=STS_Site OR contentclass=STS_Web)` |
| Microsoft 365 group sites | `(webtemplate:GROUP) AND (contentclass=STS_Site)` |
| Teams private channel sites | `(webtemplate:TEAMCHANNEL) AND (contentclass=STS_Site OR contentclass=STS_Web)` |

## YAML rules

- Indent with spaces, never with tabs. Keys of one drive share the same indentation, and the mapping lines are indented one level deeper than `mappings:`.
- In the Group Policy editor, don't use empty lines. Separate blocks with a comment line (`#`).
- Comments start with `#`, on their own line or after a value.
- Put the drive letter in quotes: `"X:"`.
- Put a value that starts with `%` in quotes: `"%USERPROFILE%"`.
- Don't put Windows paths, UNC paths, or regular expressions with a backslash in double quotes. In double quotes, YAML reads `\` as an escape character. Leave them unquoted, or use single quotes: `'\\fileserver\projects'`.
- In regular expressions, prefer `[0-9]` to `\d`, so the expression works in any quoting style.

## Examples

### Convert a Managed mapping

This Managed mapping adds one document library as `M:`:

```
https://contoso.sharepoint.com/sites/mysite/Shared%20Documents|MySite Docs|M:
```

The same drive as a Smart mapping:

```yaml
MySite Docs:
  drive-letter: "M:"
  account: contoso
  mappings:
    /: https://contoso.sharepoint.com/sites/mysite/Shared%20Documents
```

The path `/` maps the library to the root of the drive. The share is `\\konnekt\MySite Docs`.

### SharePoint libraries and folders on one drive letter

```yaml
\contoso\Departments:
  drive-letter: "Y:"
  favorite: true
  account: contoso
  mappings:
    /Fabrication: https://contoso.sharepoint.com/:f:/s/Fabrication
    /Company: https://contoso.sharepoint.com/Shared%20Documents
    /Finance: https://contoso.sharepoint.com/sites/Finance/Shared%20Documents
```

The share is `\\contoso\Departments` on drive `Y:`. `Fabrication` comes from a sharing link, `Company` is the document library of the root site, and `Finance` is the document library of the Finance site.

### Sites selected by name

```yaml
Projects:
  account: contoso
  mappings:
    /Numbered:
      type: SharePoint
      site-filter: "([0-9]{5})"
      path-format: "%site1%/%library%"
```

Only sites with a five-digit number in their name appear, each as a folder named after that number.

### Teams sites by template

```yaml
Teams:
  account: contoso
  mappings:
    /Groups:
      type: SharePoint
      query: "(webtemplate:GROUP) AND (contentclass=STS_Site)"
    /Private channels:
      type: SharePoint
      query: "(webtemplate:TEAMCHANNEL) AND (contentclass=STS_Site OR contentclass=STS_Web)"
```

### Combined drive

```yaml
Work:                    # reachable as \\konnekt\Work
  drive-letter: "W:"
  favorite: true
  account: contoso       # only needed for the foreign tenant below
  mappings:
    # the user's home folder
    /My/Local: "%HOMEDRIVE%%HOMEPATH%"
    # the user's OneDrive
    /My/OneDrive: \\OneDrive-contoso\OneDrive
    # a folder in a SharePoint library
    /Company/Project 1: https://contoso.sharepoint.com/sites/mysite/Shared%20Documents/project1/files
    # a file server share
    /Company/Project 2: \\fileserver\project2
    # a library in a partner tenant
    /Partner/Project X: https://fabrikam.sharepoint.com/teams/theTeam/Shared%20Documents
    # all sites whose name starts with "Team"
    /Teams:
      type: SharePoint
      site-filter: ".*(Team.*)"
      path-format: "%site1%/%library%"
```

## Related pages

- [Mappings](README.md)
- [Managed mappings](managed-mappings.md)
- [Auto mapping](auto-mapping.md)
- [Management options](../management-options/README.md)
