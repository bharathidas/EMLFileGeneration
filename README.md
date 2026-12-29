# EML File Generation

A Mendix module that generates EML files, either with the Microsoft Graph API or with a custom Java action.

This repository holds a Mendix Studio Pro **10.24.17** app with the module `EMLFileGeneration` and the modules it depends on. To use the module in your own app, download `EMLFileGeneration.mpk` from the [latest release](https://github.com/bharathidas/EMLFileGeneration/releases/latest).

## Dependencies

- Mendix Studio Pro 10.24.17 or a later 10.24 version
- Encryption module
- Community Commons module

## Generate EML with the Java action

1. Add the page `Email_Overview` to the navigation.
2. Enter From, To, CC, BCC, Subject, HTMLBody, DateSent, EMLFileName and any attachments, and save.
3. Click **Generate EML File**.

The Java action is `JA_GenerateEMLFile`, in `javasource/emlfilegeneration/actions`.

## Generate EML with the Microsoft Graph API

1. Set the encryption key constant of the Encryption module.
2. Add the page `EmailConfiguration_NewEdit` to the navigation and enter the Tenant ID, Client ID and Client Secret.
3. Add the page `EmailToTestGraphAPI` to the navigation, enter the email message ID and the email address, and click **Get EML file**.

See the Microsoft documentation on [getting the MIME content of a message](https://learn.microsoft.com/en-us/graph/outlook-get-mime-message) and the [mail permissions](https://learn.microsoft.com/en-us/graph/permissions-reference#mail-permissions).

## Open the app

Clone the repository and open `EMLFileGeneration.mpr` in Studio Pro 10.24.17. Studio Pro downloads the Java libraries of the Encryption module the first time you open or run the app, so an internet connection is needed. On Windows, run `git config --global core.longpaths true` before cloning.

## Issues and feature requests

https://github.com/bharathidas/EMLFileGeneration/issues
