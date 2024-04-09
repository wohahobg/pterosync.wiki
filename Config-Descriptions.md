### Configuration Options

#### `game_panel`
- **Description**: Specifies the game panel the module supports. Supported panels include Wisp and Pterodactyl.
- **Default Value**: `pterodactyl`

#### `swap_as_gb`
- **Description**: When enabled, specifies swap amounts in GB instead of MB.
- **Default Value**: `false`

#### `disk_as_gb`
- **Description**: When enabled, specifies disk amounts in GB instead of MB.
- **Default Value**: `true`

#### `memory_as_gb`
- **Description**: When enabled, specifies memory amounts in GB instead of MB.
- **Default Value**: `true`

#### `show_server_information`
- **Description**: When enabled, shows server information such as online players, max players, and server status. Utilizes `api.gamecms.org` for this feature. If some games do not work, opening a GitHub issue with detailed information is recommended.
- **Default Value**: `true`

#### `enable_client_area_password_changer`
- **Description**: When enabled, clients are allowed to change their Pterodactyl passwords directly from the product view in the WHMCS client area.
- **Default Value**: `false`

#### `enable_whmcs_user_sync`
- **Description**: This feature links WHMCS and Pterodactyl, syncing account updates like password changes using the client's ID and email. It ensures game server and billing details match across both platforms. For simplicity and to avoid mix-ups, it's best to disable direct password changes in the client area, keeping everything streamlined and consistent.
- **Default Value**: `false`

#### `use_alias_ip`
- **Description**: This feature allows you to use the use alias ip, note if the alias ip is empty the module will skip and store the IP.
- **Default Value**: `false`

