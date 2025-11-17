# User Manual

Welcome to the PassVault User Manual. This guide will walk you through the features of PassVault and help you manage your passwords securely.

## Core Concepts

*   **Master PIN**: This is the single, most important PIN you will create. It encrypts and locks your entire vault. **If you forget your Master PIN, your data cannot be recovered.** Choose a strong, memorable PIN.
*   **Offline Vault**: All your data is stored locally on your Android device and is encrypted. It is never sent to any server, ensuring your privacy and security.

## First-Time Setup

When you open PassVault for the first time, you will be prompted to create your secure vault.

1. **Launch PassVault**.
1. You will be asked to **create a Master PIN**. Enter a strong PIN that you will not forget.
1. The PIN length is 4 numbers only.
1. **Confirm your Master Password** by entering it again.
1. Tap **"Save"**. Your secure, encrypted vault is now ready.

## Main Features

### Adding a New Password

To save a new password to your vault:

1.  Unlock your vault by entering your Master Password.
2.  On the main screen, tap the **`+` (Add)** button, located at the bottom-right corner.
3.  Fill in the details for the new entry:
    *   **Title**: A name for the entry (e.g., "Google Account", "My Bank").
    *   **Username / Email**: Your login username or email.
    *   **Password**: The password for the service. You can use the built-in **Password Generator** to create a strong, random password.
    *   **URL**: The website address (optional)[**_Not yet implemented!_**].
    *   **Notes**: Any additional information you want to store securely (optional).
4.  Tap **"Save"** to add the entry to your vault.

<img src="https://raw.githubusercontent.com/jksalcedo/PassVault/master/metadata/en-US/images/phoneScreenshots/3.jpg" alt="Add Password" width="300">

### Viewing and Editing Passwords

To find and use a saved password:

1.  Unlock your vault.
2.  Your saved entries will be listed on the main screen. You can **scroll** through the list.
3.  **Tap on an entry** to view its details.
4.  To copy your username or password, tap the **copy button** next to the respective field.
5.  To make changes, tap the **"Edit"** button, modify the details, and then tap **"Save"**.

<img src="https://raw.githubusercontent.com/jksalcedo/PassVault/master/metadata/en-US/images/phoneScreenshots/6.jpg" alt="View Password" width="300">

### Deleting a Password

1.  Open the entry you wish to delete.
2.  Tap the **"Delete"** button (or trash can icon).
3.  Confirm that you want to permanently delete the entry.

## Security Features

*   **Auto-Lock**: For your security, the vault will automatically lock after a set period of inactivity or when you close the app. You will need to enter your Master Password again to unlock it.
*   **Strong Encryption**: Your data is protected with industry-standard encryption (AES-256) to ensure it remains private and secure.

## Backup and Restore

Since PassVault is an offline application, it is **crucial that you back up your vault regularly**. If you lose your phone or uninstall the app without a backup, your data will be lost.

### How to Export Your Vault data

1. Go to the **"Settings"** menu in the app.
1. Select **"Export Data"**.
1. You will be prompted to enter a password for the first time to encrypt your exported data if you turned on **"Encrypt Backups"** option.
1. Choose a location to save your encrypted backup file. **Store this file in a safe place**, such as on your computer, a USB drive, or a secure cloud storage service.
> By default, the exported data file format is JSON. You can choose between JSON or CSV in the settings.

### How to Import Your Vault data

1.  In the settings of PassVault, choose the **"Import"** option.
2.  Locate your encrypted data file.
3.  You will be prompted to enter the **Password** that was used when the data was exported.
4.  Your vault and all its entries will be imported.