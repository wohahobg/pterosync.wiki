With **Server Configuration Access**, you can empower your clients to manage their server settings directly from the WHMCS panel, offering them a seamless and centralized experience in one place.

### How to Enable Server Configuration Access:

1. Open your `config.json` file and set `allow_variables_edit` to `true`.
2. Edit the product you wish to configure in WHMCS.
3. For the `Server Configuration Access` option, choose one of the following settings:
   * **Do not allow**
   * **Allow both startup and settings modifications**
   * **Allow only startup modifications**
   * **Allow only settings modifications**

> [!CAUTION]
> Version **1.4** currently supports only the **Allow only settings modifications** option. The startup modifications feature is under maintenance and will be available in a future update.
