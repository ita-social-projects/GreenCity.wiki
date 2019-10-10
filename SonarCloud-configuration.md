### Travis CI setup
First need to setup _“Travis CI”_ plugin on github project, please do next:
1.	Find in github marketplace _“Travis CI”_ or go for link  https://github.com/marketplace/travis-ci.
2.	Click on button  _“Set up a free trial”_ and choose _“Open Source”_ price (or another one) and click on button _“Install it for free”_
3.	Then click on button _“Complete order and begin installation”_
4.	Choose _“Only select repository”_
5.	Click on _“Select repositories”_ and select your repository from list.
6.	Click _“Install”_ button
7.	At redirected page (https://travis-ci.com/)  click _“Sign in with GitHub”_  then click _“Sign Up with GitHub”_
8.	Click _“Authorize travis-pro”_
9.	On redirected page you should see name of your repository in list.

### SonarCloud setup
To setup SonarCloud plugin to github project, please do next:
1.	Find in github marketplace _“SonarCloud Scan”_ plugin or go for link  https://github.com/marketplace/actions/sonarcloud-scan.
2.	Click _“Use latest version”_
3.	Go for link https://sonarcloud.io/
4.	Click _“Log in”_
5.	Select _“With GitHub”_
6.	Click _“Analyze new project”_
7.	Click _“Choose an organization on GItHub”_
8.	Select _“Only select repositories”_
9.	Click _“Select repositories”_
10.	Select your project from list
11.	Click _“Install”_
12.	Input key, or leave by default
13.	Click _“Continue”_
14.	Choose plan _“Free plan”_ or another one.
15.	Click _“Create organization”_
16.	Click on your project from list (should be selected after clicking)
17.	Click _“Set up”_
18.	Below _“With Travis CI”_ click on _“Configure analysis”_
19.	Click "continue"
20.	Choose Maven
21.	From point “b.Configure the scanner” copy “organization” and “Dsonar.projectKey” values  to the next step.
22.	Create file “.travis.yml” in your project with next content:
### .travis.yml
            language: java
            dist: trusty

            addons:  
                sonarcloud:  
                    organization: "YOUR-ORGANIZATION"  
                    token:  
                        secure: "YOUR-TOKEN"
            
            jdk:  
            - oraclejdk8

            script:   
            - mvn clean org.jacoco:jacoco-maven-plugin:prepare-agent install sonar:sonar -Dsonar.projectKey=YOUR-PROJECT-KEY -DskipTests=true


*If you want to run test on Travis CI, please delete  next string _“-DskipTests=true”_. But if at least one test fail,  Travis CI will build with error. 

**How to get secure token will be described in next steps

23.	Go to the link https://sonarcloud.io/account/security/  or press at header on the top right icon button and select _“My Account->Security”_
24.	Input your login into InputForm with Text _“Enter Token Name”_ and press button _“Generate”_. To see your login please go for the link https://sonarcloud.io/account 
25.	Copy and insert obtained token to the _“.travis.yml”_ file to  the _“secure”_ field. 
26.	Push changes to your branch and merge with dev. For all next pull requests with included _“.travis.yml”_ file, there will be result of Travis CI built in pull request on git and then in several minutes result of SonarCloud scanning. Bad result of build Travis CI (will be errors) means, that project can’t compile and you should fix bugs in your code. 
