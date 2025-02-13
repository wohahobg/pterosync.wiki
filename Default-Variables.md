# 🛠 Default Server Variables

This section allows you to set **default server variables**. These variables are crucial for configuring server settings, such as **player limits, environmental parameters, or other custom settings**.

> ⚠ **Important:** The variables used here **must** match those available in your **Pterodactyl Egg settings**. This ensures that the variables in your JSON configuration are recognized and applied correctly by **Pterodactyl**.

## 📌 JSON Format
Default variables should be defined using **JSON format** for structured and clear configuration.

### ✅ Example:
```json
{
  "MAX_PLAYERS": "30"
}
```
💡 **Make sure that variables like** `MAX_PLAYERS` **exist in your Pterodactyl Egg settings**. Otherwise, they won’t work.

### 🛠 Validating Your JSON
To ensure your JSON is formatted correctly, use [JSONLint](https://jsonlint.com) ✅.

---

## 🎛 WHMCS Configurable Options

You can use **Default Variables** in your **WHMCS Configurable Options**. Just ensure that your **Configurable Option exists in your Default Variables JSON and pterodacatyl Egg by itself.**, as shown above.
