# Installing the Plugin
First and foremost, SonarQube must be installed on a server or computer to use the **analyzeR** plugin. This information is available on [SonarQube's documentation](https://docs.sonarqube.org/latest/setup/overview/) and is external to the plugin.

**analyzeR** is provided as a `*.jar` file as requested by SonarSource. Although multiple releases may be available, it is recommended to check those compatible with the installed version of SonarQube. Once the `*.jar` file has been downloaded, it must be copied into `\$SONARQUBE\_HOME/extensions/plugins`; any prior versions of **analyzeR** must be removed from that folder before restarting SonarQube.

Then, the SonarQube server must be started, depending on how it was installed. The same link for the official documentation provides different alternatives.




# Analyzing an R Package

Packages cannot be analyzed online and must be downloaded to the server. In the root directory of the R package (namely, where the `*.Rproj` file is located), a new file called `sonar-project.properties` must be created, following the structure presented in the code below, which must contain the line linking to the `metrics.json` file. This will ensure that the _RScanner_ component outputs the corresponding `metrics.json` file. 

```
# SonarQube Project Properties.
sonar.projectKey=orq.sonarsource.plugins.rtechnicaldebt:set6-demo
sonar.projectName=set6-demonstration
sonar.sources=R
sonar.host.url=http://localhost:9000
sonar.sourceEncoding=UTF-8

# This is the metrics file. Do not change this.
sonar.r.tdebt.output=metrics.json
```

## Scanning the Code

Once that file is created, **analyzeR** can be used to examine the project. This process is initiated through a console command that requires two steps: 
1. Navigating towards the `R` folder of the project, and 
1. Initiating the scan with `python3 RScanner.py ./R/*.R`. 

Once activated, **analyzeR** will begin exploring the R package, listing the files that are being processed as a console output (see Figure below). Note that this process cannot be interrupted, or the results will be corrupted, forcing to recommence the scan. The time duration that the scan needs to complete the process depends on the number of files to scan and measure and the number of implemented metrics.

![Running Scanner](https://i.ibb.co/HK5Kkb9/run-rscanner.png)


## Visualising the Results

To continue, the user must ensure they have a working login ID and password to the corresponding SonarQube instance, or SonarQube itself will not be accessible. 

When running SonarQube over **Windows**, the path to the SonarScanner installation must have been previously added to the environmental variable `\$PATH` (for the entire computer, and not only for the user). If this is not done, the following commands will fail due to SonarQube's errors, extraneous to **analyzeR**. To understand which variables must be set, we refer developers to [SonarQube's official installation manual](https://docs.sonarqube.org/latest/setup/overview/).

Once the `metrics.json` has been created for that particular package, and the above data steps are completed, the _RPlugin_ can be run to obtain a visualization of the metrics. This is done with another console command, executed again in the packages' `R` folder: `sonar-scanner -Dsonar.login=<login-id> -Dsonar.password=<sonar-password>` (replace with the corresponding _login ID_ and _password_). 

### Per-File Visualisation

After the plugin has processed all corresponding source files, the results will be visible in the 'Code' tab on SonarQube, as seen below. Note this figure only provides an excerpt of our example case. Project-wide metrics are displayed under the 'Measures Tab' to differentiate them from the default SonarQube measures, exhibited separately.

![After Scanner](https://i.ibb.co/Y3nSQH0/sonarqube-after-scanner.png)

To view detailed measures for each file, the developer must:

1. Browse the scanned files in the interface.
2. Click on the corresponding file name. 
3. The above will load an interface to explore that file's source code. 
4. On the top-right corner, there is a three-line mobile menu. Click on it, and select is `Show All Measures'.


### Code-Based Visualisation

These can also be accessed from the `Measures' tab after navigating to the corresponding file. Class-specific metrics are displayed only within the terminal (both for Linux/Windows) without needing an additional command. This is seen in the code snippet. Each class is stated in an individual line by name, followed by the metrics' acronym and the value measured.

```
Class Class = Properties{CBO=1, CA=0, CE=0, MI=0.0, LCOM=1.0434782608695652}
Class Class = Set{CBO=11, CA=0, CE=0, MI=0.0, LCOM=1.0153846153846153}
Class Class = SetWrapper{CBO=4, CA=0, CE=0, MI=0.0, LCOM=1.0909090909090908}
Class Class = ComplementSet{CBO=1, CA=0, CE=0, MI=0.0, LCOM=1.05}
Class Class = ExponentSet{CBO=1, CA=0, CE=0, MI=0.0, LCOM=1.0909090909090908}
Class Class = ProductSet{CBO=1, CA=0, CE=0, MI=0.0, LCOM=0.0}
Class Class = PowersetSet{CBO=1, CA=0, CE=0, MI=0.0, LCOM=0.0}
Class Class = UnionSet{CBO=1, CA=0, CE=0, MI=0.0, LCOM=0.0}
Class Class = Complex{CBO=1, CA=0, CE=0, MI=0.0, LCOM=0.0}
Class Class = ConditionalSet{CBO=2, CA=0, CE=0, MI=1.0, LCOM=1.0384615384615385}
```
