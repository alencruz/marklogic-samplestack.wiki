1. Install [Eclipse](http://www.eclipse.org/downloads/) This guide uses Luna.
1. Look for [STS](https://spring.io/tools/sts/all)
1. Use the link for STS within Luna.  Help->Install Software, Add Repository
![Get STS](http://storage7.static.itmages.com/i/14/0717/h_1405614630_6556586_e2434c3752.png)
1. Select "Gradle IDE" from the available options.
![Gradle IDE](http://storage9.static.itmages.com/i/14/0717/h_1405614468_2863647_d222072525.png)
1. Restart Eclipse when prompted
1. File->Import, then "Gradle Project".  
![Import gradle project](http://storage6.static.itmages.com/i/14/0723/h_1406133699_7435422_f141e8a05f.png)
1. Navigate to marklogic-samplestack/appserver/java-spring, then click "Build Model"
1. Select the project that results.  Your new workbench should look like this:
![New workbench](http://storage7.static.itmages.com/i/14/0717/h_1405614455_5211331_dddd56aaa8.png)
1. To run the gradle tasks for samplestack, right-click on the project, find "Gradle" and use the quick tasks launcher.  (ctrl-shift-alt-R).  Try "assemble" or "unitTest"
![Task runner](http://storage5.static.itmages.com/i/14/0717/h_1405614886_8049785_e1c673571b.png)

