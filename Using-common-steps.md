## Create feature files
- Create a directory to store the feature files. 
- You can use subdirectories to organize and group the files together.
- You can clone from an existing feature file.
- Do not create feature files directly in the `features` folder.
![image](https://github.com/user-attachments/assets/506424ec-fb61-4bb4-af26-29a9028f82e1)

## Using common steps
- You can write scenarios with predefined common steps, but these are not closely aligned with business language. Therefore, it's not recommended unless you're a developer, and the scenarios won't be reviewed by a BA or PO.
![image](https://github.com/user-attachments/assets/a87e7aec-5428-430b-b720-2e0ed3363964)
- Make sure to assign tags to your feature. If you want to run the feature you're working on, add the tag @wip and use the terminal to execute it:
  > mvn test -P wip 
- You can add the step `I wait 7 seconds` to slow it down, allowing you to observe how it works.
- Your terminal will look like this after a successful run:
![image](https://github.com/user-attachments/assets/6720846c-371f-484d-aa1d-6e57f4fd5e05)
- You can get the test report in `target` folder:
![image](https://github.com/user-attachments/assets/15d142f7-5d71-47ac-b38e-cec8d1443feb)
![image](https://github.com/user-attachments/assets/64966af3-1621-4ee1-8ed3-421ed0e4eda4)
- Don't forget to remove the wait step and the `@wip` tag once you're done with the scenario.