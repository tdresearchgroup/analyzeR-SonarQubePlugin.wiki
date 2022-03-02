# Installing the Plugin
First and foremost, SonarQube must be installed on a server or computer to use the **analyzeR** plugin. This information is available on [SonarQube's documentation](https://docs.sonarqube.org/latest/setup/overview/) and is external to the plugin.

**analyzeR** is provided as a `*.jar` file as requested by SonarSource. Although multiple releases may be available, it is recommended to check those compatible with the installed version of SonarQube. Once the `*.jar` file has been downloaded, it must be copied into `\$SONARQUBE\_HOME/extensions/plugins`; any prior versions of **analyzeR** must be removed from that folder before restarting SonarQube.

Then, the SonarQube server must be started, depending on how it was installed. The same link for the official documentation provides different alternatives.