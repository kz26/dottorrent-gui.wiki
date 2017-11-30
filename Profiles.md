Dottorrent-gui supports the import and export of profiles, which makes it easy for users to easily create torrents using different trackers and settings. Dottorrent-gui profiles are simple JSON files, of which a specification is provided below. Operators of BitTorrent trackers and communities can also use this specification to generate preconfigured tracker profiles for their users.

```json
{
    "trackers": [list of strings],
    "web_seeds": [list of strings],
    "exclude": [list of strings],  # filename exclusion patterns
    "private": boolean,
    "source": string  # source string
    "compute_md5": boolean
}
```