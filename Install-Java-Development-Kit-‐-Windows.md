## Step 1: Download JDK (Java Development Kit)
1. Visit the official Java download page: You can download the latest JDK from either Oracle or OpenJDK. Here are two popular options:
* Oracle JDK: [Oracle JDK Downloads](https://www.oracle.com/java/technologies/javase-downloads.html)
* OpenJDK: [AdoptOpenJDK](https://adoptopenjdk.net/) or [Temurin](https://adoptium.net/).

2. Choose the latest JDK version: On the download page, select the latest version (or the version you need) and download the Windows installer.

3. Download the appropriate installer: Choose the .msi installer for Windows x64.

## Step 2: Install JDK
1. Run the installer: Once the download is complete, double-click the .msi file to start the installation process.

2. Follow the installation instructions:
* Choose the installation folder (you can keep the default folder or change it).
* Click Next and complete the installation process.

## Step 3: Set Up the `JAVA_HOME` Environment Variable
To ensure your Windows system recognizes the newly installed version of Java, you need to configure the `JAVA_HOME` environment variable.

1. Open the System Properties window:
* Right-click on This PC on your desktop or in File Explorer, and select Properties.
* Click on Advanced system settings on the left side.
* In the System Properties window, click the Environment Variables... button.

2. Add the `JAVA_HOME` variable:
* Under System variables, click New....
* Set the variable name to `JAVA_HOME`.
* For the variable value, enter the path to the JDK installation directory. For example:
   > C:\Program Files\Java\jdk-23
* Click **OK** to save.

3. Add Java to the `PATH`:
* In the System variables section, locate the `Path` variable, then select it and click Edit.
* Click New and add the following line at the end:
   > %JAVA_HOME%\bin
* Click **OK** to save.

## Step 4: Verify the Installation
1. Open Command Prompt: Press `Windows + R`, type `cmd`, and press Enter.
2. Check the Java version: Run the following command to verify that Java has been installed correctly:
  > java -version
If everything was installed correctly, you will see the version of the newly installed Java. For example:
![image](https://github.com/user-attachments/assets/4a7a5dc4-2524-4e80-9dc9-19f853f55e29)


***
After completing these steps, the latest version of Java will be installed and correctly configured on your Windows system. You can now start developing or running Java applications without any issues.