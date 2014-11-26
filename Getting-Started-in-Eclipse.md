1. Install [Eclipse](http://www.eclipse.org/downloads/). This guide uses Luna.
1. Look for [STS](https://spring.io/tools/sts/all)
1. Use the link for STS within Luna.  Help->Install Software, Add Repository
1. Select "Gradle IDE" from the available options.
![Gradle IDE](http://i.imgur.com/88eBkaS.png)
1. Restart Eclipse when prompted
1. File->Import, then "Gradle Project".  
![Import gradle project](http://i.imgur.com/32ytiMW.png)
1. Navigate to marklogic-samplestack/appserver/java-spring, then click "Build Model"
![Build Model](http://i.imgur.com/ujpU53v.png)
1. Select the project that results.  Your new workbench should look like this:
![New workbench](http://i.imgur.com/fbRN1r3.png)
1. To run the gradle tasks for samplestack, right-click on the project, find "Gradle" and use the quick tasks launcher.  (ctrl-shift-alt-R).  Try "assemble" or "unitTest"
![Task runner](http://i.imgur.com/wOeoUOQ.png)

