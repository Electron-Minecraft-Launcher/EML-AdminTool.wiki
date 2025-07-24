EML AdminTool allows you to manage the Launcher version. You can upload Launcher updates through the Bootstraps feature, which will be downloaded by players' Launchers.

![Bootstraps](bootstraps.png)

# Bootstraps

Bootstraps are small files that help the Launcher to update itself. You can upload new Bootstrap files through the EML AdminTool, and they will be used by the Launchers to update to the latest version.

Click the three dots at the top right corner of the Bootstrap (the button appears when you hover over the "Bootstraps and Launcher version" section) to upload a new Bootstrap file.

![Change Bootstraps](change-bootstraps.png)

Then, you have to provide :
* the new version of the Launcher (the version must be set according to [SemVer](https://semver.org/) rules, and must be higher than the current version),
* the Bootstrap for each platform (Windows, macOS, Linux) that you want to update. You always need to provide a Bootstrap for each platform, even if the file is the same as the previous version.

If you don't want to provide a Bootstrap for a specific platform, you can just upload a dummy file (for example, an empty file with the correct extension) for that platform.

> [!NOTE]
> Bootstrap files are automatically renamed to `<servername>-launcher_<platform(win|mac|lin)-<version(x.y.z).<ext>`.

You can also remove a Bootstrap by clicking the trash can button next to the Bootstrap file. This will delete the Bootstrap file from the server, and the Launcher will no longer be able to use it for updates.