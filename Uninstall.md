To uninstall, stop the service then remove it with [sc delete](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-delete)

`net stop LogShippingService`

`sc.exe delete LogShippingService`

If you delete the service before stopping it, a reboot will be required before the service is removed