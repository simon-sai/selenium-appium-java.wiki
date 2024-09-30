### Set env
* Create `env-configs.properties` from `env-configs.properties.default`
* Ask your team if you dont have `USERNAME` and `PASSWORD`
![image](https://github.com/user-attachments/assets/a4de5d1d-a003-4d28-9912-9b2cc0a5cfdf)

### Run demo web
* Go to the root folder of the project, where `pom.xml` exists, and run:
 >mvn test -P runner -Dcucumber.filter.tags="@google"
* If nothing wrong, Google test cases start running with `BUILD SUCCESS` at the end.
![image](https://github.com/user-attachments/assets/9b8e40af-94a5-4484-b0cf-2c4f5db994e8)

### Run demo Android
* Connect to a real device or start a simulator, then open a terminal and run:
 > appium
* Make sure your apppium successfully runs with drivers.: flutter-integration, uiautomator2
![image](https://github.com/user-attachments/assets/24e182e0-53d3-4b8e-bcf3-8edf1a30929f)

* If you have only 1 device connected, Appium will use that one.
* If you have more than one, you need to set the device name in the env file.
![image](https://github.com/user-attachments/assets/eebfc4c3-16a3-4b58-8b88-8867f90dbff6)
* To get device name, run command below:
 > adb devices

![image](https://github.com/user-attachments/assets/1a55cd92-b299-4b37-bed2-52ce7f1bff13)

* Now, open a new termial while the `appium` server is still working and run:
  >  mvn test -P runner -Dcucumber.filter.tags="@demoAndroid"
* You will see a few scenarios run; if any of them fail, you need to talk to the QA Leader.
![image](https://github.com/user-attachments/assets/698334ca-bcd5-40cf-bcfe-8490a9ebeb3b)

***
If you finish all steps above, your local is ready to work with.
Congratulation.