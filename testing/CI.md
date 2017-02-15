# Continuous integration  

## CI mechanisms  

+ Provide a CI configuration file  
+ Put the file in the repository  
+ Connect to server after each push to the remote repository  
+ Fire all the light tests.   

Algo test will be heavier so:
+ Build server which will fire all of those tests once without being triggered by GitHub  
+ Fire once in a week or overnight   

## Tools:  

travis circle jenkins  