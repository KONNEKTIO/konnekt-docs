# Mappings

Mappings decide which SharePoint sites, document libraries, and folders your users see in File Explorer, and which of them get a drive letter. KONNEKT offers three methods. This page compares them and helps you pick the right one for each requirement.

## The three methods

**[Auto mapping](auto-mapping.md)** is on by default. KONNEKT finds every SharePoint site the user has access to through SharePoint search and shows it in File Explorer. You can narrow the sites with a search query and choose whether KONNEKT shows only the default document library or all libraries of each site. No list to maintain: new sites appear on their own, removed permissions make sites disappear.

**[Managed mappings](managed-mappings.md)** add specific sites or document libraries for everyone who gets the policy, one line per site or library. Each line can carry a name, a drive letter, a tenant, and the favorite flag. Use them for the few locations every user needs as a fixed drive.

**[Smart mappings](smart-mappings.md)** let you design the drive itself. One YAML definition builds a network drive out of any mix of SharePoint sites, libraries and folders, sets of sites selected by a name pattern or search query, file server shares, and local folders.

{% hint style="info" %}
Smart mappings are available in KONNEKT 3.0.0 or newer, on Windows only. 3.0.0 is currently a public beta.
{% endhint %}

## Comparison

| | Auto mapping | Managed mappings | Smart mappings |
|---|---|---|---|
| Who decides what appears | SharePoint permissions, optionally narrowed by a query | The admin, entry by entry | The admin, entry by entry or by pattern |
| Default | On | Not configured | Not configured |
| One entry maps | All sites found by the query | One site or one document library | A whole drive with any number of folders |
| SharePoint folder as target | No | No | Yes |
| Several sites in one drive | No | No | Yes |
| Sites selected by name pattern | Yes, with a KQL query | No | Yes, with a regular expression or a KQL query |
| Drive letters | OneDrive only | Yes, per entry | Yes, per drive |
| File server shares and local folders | No | No | Yes |
| Policy | Sharepoint Sites Query, Sharepoint Sites Autodiscovery | Sharepoint Sites | Smart Mappings |
| Format | KQL query | One line per entry | YAML |

## Which method for which requirement

| Requirement | Method |
|---|---|
| Every user sees every site they have access to, without anyone maintaining a list | [Auto mapping](auto-mapping.md) |
| Users only see sites whose name starts with "Project" | [Auto mapping](auto-mapping.md#site-scope) with a site query |
| Users see all document libraries of a site, not only the default one | [Auto mapping](auto-mapping.md#map-all-document-libraries) |
| Teams private and shared channels appear | [Auto mapping](auto-mapping.md#site-scope) with a site query |
| Finance gets its library as `F:` on every PC | [Managed mappings](managed-mappings.md#assign-a-drive-letter) |
| A site from a partner tenant appears for users with an account there | [Managed mappings](managed-mappings.md#map-foreign-tenant) |
| OneDrive gets a different drive letter, or none | [Managed mappings](managed-mappings.md#drive-letter-for-onedrive), Connect drive policy |
| A folder deep inside a library becomes its own drive | [Smart mappings](smart-mappings.md) |
| One `P:` drive collects the project libraries of several sites | [Smart mappings](smart-mappings.md#sharepoint-libraries-and-folders-on-one-drive-letter) |
| Every site matching `PRJ-*` appears in one folder, named without the prefix | [Smart mappings](smart-mappings.md#sharepoint-collections) |
| SharePoint content and a file server share appear side by side in one drive | [Smart mappings](smart-mappings.md#combined-drive) |

## What users can change themselves

Users can add a document library that no mapping covers, and change the drive letter of their OneDrive unless a policy locks it. Both are described in the user manual:

- [Add a document library](../../usage/add-a-document-library.md)
- [Change your OneDrive drive letter](../../usage/change-onedrive-drive-letter.md)

## Related pages

- [Management options](../management-options/README.md)
- [Some sites or libraries do not appear in KONNEKT](../../troubleshooting/causes-of-missing-content/some-sites-or-libraries-do-not-appear-in-konnekt.md)
- [Multi-Geo](../../troubleshooting/multi-geo.md)
