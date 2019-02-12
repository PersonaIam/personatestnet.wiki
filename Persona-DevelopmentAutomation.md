1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>
3.  <span>[Persona Documentation](Persona-Documentation_44924929.html)</span>

<span id="title-text"> Persona Development : Automation </span>
===============================================================

Created by <span class="author"> Remus Golgot</span>, last modified on Jan 17, 2019

<a href="https://www.terlici.com/2015/09/29/automated-testing-with-node-express-github-and-jenkins.html" class="uri" class="external-link">https://www.terlici.com/2015/09/29/automated-testing-with-node-express-github-and-jenkins.html</a>

<a href="https://lethalbrains.com/integrating-jenkins-with-github-node-js-and-slack-e8fc4d2271b5" class="uri" class="external-link">https://lethalbrains.com/integrating-jenkins-with-github-node-js-and-slack-e8fc4d2271b5</a>

**<span style="color: rgb(255,0,255);">Prerequisites :</span>**
---------------------------------------------------------------

-   **Jenkins installation**
    ****
    -   <a href="https://websiteforstudents.com/install-jenkins-on-ubuntu-16-04-17-10-18-04-lts-server/" class="uri" class="external-link">https://websiteforstudents.com/install-jenkins-on-ubuntu-16-04-17-10-18-04-lts-server/</a>

<span style="color: rgb(128,128,128);">*sudo add-apt-repository ppa:webupd8team/java*</span>
<span style="color: rgb(128,128,128);">*sudo apt update*</span>
<span style="color: rgb(128,128,128);">*sudo apt install oracle-java8-installer*</span>
<span style="color: rgb(128,128,128);">*sudo apt install oracle-java8-set-default*</span>
<span style="color: rgb(128,128,128);">*cd /tmp && wget -q -O - <a href="https://pkg.jenkins.io/debian-stable/jenkins.io.key" class="uri" class="external-link">https://pkg.jenkins.io/debian-stable/jenkins.io.key</a> | sudo apt-key add -*</span>
<span style="color: rgb(128,128,128);">*echo 'deb <a href="https://pkg.jenkins.io/debian-stable" class="uri" class="external-link">https://pkg.jenkins.io/debian-stable</a> binary/' | sudo tee -a /etc/apt/sources.list.d/jenkins.list*</span>
<span style="color: rgb(128,128,128);">*sudo apt update*</span>
<span style="color: rgb(128,128,128);">*sudo apt install jenkins*</span>

-   **add jenkins user in the sudoers file**
    -   <span style="color: rgb(128,128,128);">*visudo -f /etc/sudoers*</span>
    -   *(last line of the file ) : <span style="color: rgb(128,128,128);">jenkins ALL = (ALL) NOPASSWD:ALL</span>*

-   **Jenkins configurations**
    -   add jenkins secret
    -   install default plugins
    -   create admin user
    -   make sure the port Jenkins is running on is different than **8080** ( which is by default used by the private IPFS node)
        -   *<span style="color: rgb(128,128,128);">`sudo nano /etc/default/jenkins`</span>*
            <span style="color: rgb(153,153,153);">`#port for HTTP connector (default 8080; disable with -1) Http_port = 8888`</span>

-   **libpq-dev**
    -   <span style="color: rgb(153,153,153);">*sudo apt-get update*</span>
    -   <span style="color: rgb(153,153,153);">*sudo apt-get install -yyq postgresql postgresql-contrib libpq-dev*</span>

-   **.npm permissions
    **
    -   <span style="color: rgb(153,153,153);">*mkdir ~/.npm-global*</span>
    -   <span style="color: rgb(153,153,153);">*npm config set prefix '~/.npm-global'*</span>
    -   <span style="color: rgb(153,153,153);">*export PATH=~/.npm-global/bin:$PATH*</span>

-   **mocha-junit-reporter**
    -   **<a href="https://github.com/michaelleeallen/mocha-junit-reporter" class="uri" class="external-link">https://github.com/michaelleeallen/mocha-junit-reporter</a>**
        -   *<span style="color: rgb(153,153,153);">npm install -g mocha-junit-reporter</span>*

-   **Groovy**
    -   <span style="color: rgb(153,153,153);">*sudo apt-get install groovy*</span>
    -   install the Groovy Jenkins plugin

-   **make sure the jenkins service is running**
    -   <span style="color: rgb(153,153,153);">*service jenkins status*</span>

-   **make sure the postgresql service is running**
    -   <span style="color: rgb(153,153,153);">*service postgresql status*</span>

**<span style="color: rgb(255,0,255);">Build Job</span>**
---------------------------------------------------------

-   <span style="color: rgb(0,0,0);">if successful, triggers **Run Node** and **Run Tests** jobs</span>
-   <span style="color: rgb(0,0,0);">stops internally after npm install is complete</span>
-   <span style="color: rgb(0,0,0);">shell script step :</span>

<span style="color: rgb(153,153,153);">*if (sudo netstat -ltnp | grep -w '4100') then sudo fuser -k 4100/tcp; fi*</span>
<span style="color: rgb(153,153,153);">*echo 'initializing database ...'*</span>
<span style="color: rgb(153,153,153);">*sudo -u postgres psql -c 'drop database persona\_localnet'*</span>
<span style="color: rgb(153,153,153);">*sudo -u postgres psql -c 'create database persona\_localnet'*</span>
<span style="color: rgb(153,153,153);">*sudo mkdir -p /home/persona*</span>
<span style="color: rgb(153,153,153);">*export PJ\_HOME=/home/persona/personatestnet*</span>
<span style="color: rgb(153,153,153);">*sudo rm -rf $PJ\_HOME*</span>
<span style="color: rgb(153,153,153);">*echo 'cloning repo ...'*</span>
<span style="color: rgb(153,153,153);">*cd /home/persona*</span>
<span style="color: rgb(153,153,153);">*sudo git clone <a href="https://github.com/PersonaIam/personatestnet.git" class="uri" class="external-link">https://github.com/PersonaIam/personatestnet.git</a>*</span>
<span style="color: rgb(153,153,153);">*cd personatestnet*</span>
<span style="color: rgb(153,153,153);">*echo 'npm install ... '*</span>
<span style="color: rgb(153,153,153);">*sudo npm cache clean --force*</span>
<span style="color: rgb(153,153,153);">*sudo chown -R jenkins $PJ\_HOME*</span>
<span style="color: rgb(153,153,153);">*sudo chown -R jenkins /var/lib/jenkins/*</span>
<span style="color: rgb(153,153,153);">*npm install --save-dev mochawesome*</span>
<span style="color: rgb(153,153,153);">*sudo npm install --prefix /home/persona --save-dev node-json2html*</span>
<span style="color: rgb(153,153,153);">*npm install*</span>

**<span style="color: rgb(255,0,255);">Run Node Job</span>**
------------------------------------------------------------

-   <span style="color: rgb(0,0,0);">triggered by the **Build** job <span style="color: rgb(0,0,0);">( only if the upstream job is successful )</span></span>
-   <span style="color: rgb(0,0,0);">stopped by the **Stop Node** job
    </span>
-   <span style="color: rgb(0,0,0);">shell script step</span>

<span style="color: rgb(153,153,153);">*if (sudo netstat -ltnp | grep -w '4100') then sudo fuser -k 4100/tcp; fi*</span>

<span style="color: rgb(153,153,153);">*sleep 5s*</span>

<span style="color: rgb(153,153,153);">*export PJ\_HOME=/home/persona/personatestnet*</span>

<span style="color: rgb(153,153,153);">*cd $PJ\_HOME*</span>

<span style="color: rgb(153,153,153);">*sudo npm run start:localnet*</span>

**<span style="color: rgb(255,0,255);">Run Tests Job</span>**
-------------------------------------------------------------

-   <span style="color: rgb(0,0,0);">triggered by the **Build** job ( only if the upstream job is successful )
    </span>
-   <span style="color: rgb(0,0,0);">stops internally when all the tests are executed</span>
-   <span style="color: rgb(0,0,0);">triggers **Stop Node** job</span>
-   <span style="color: rgb(0,0,0);">shell script step \#1</span>

<span style="color: rgb(153,153,153);">*sleep 300s*</span>

<span style="color: rgb(153,153,153);">*export PJ\_HOME=/home/persona/personatestnet*</span>

<span style="color: rgb(153,153,153);">*echo $PJ\_HOME*</span>

<span style="color: rgb(153,153,153);">*cd $PJ\_HOME*</span>

<span style="color: rgb(153,153,153);">*node\_modules/mocha/bin/mocha test/api/business --reporter mochawesome*</span>

-   <span style="color: rgb(153,51,0);"><span style="color: rgb(0,0,0);">shell script step \#2</span></span>

<span style="color: rgb(153,153,153);">*sudo su*</span>

<span style="color: rgb(153,153,153);">*cp /home/persona/personatestnet/mochawesome-report/mochawesome.html '/var/lib/jenkins/workspace/Run Tests'*</span>

<span style="color: rgb(153,153,153);">*cp /home/persona/personatestnet/mochawesome-report/mochawesome.json '/var/lib/jenkins/workspace/Run Tests'*</span>

<span style="color: rgb(153,153,153);">*node /home/persona/main.js*</span>

<span class="confluence-embedded-file-wrapper"><a href="/wiki/download/attachments/137789441/main.js?version=3&amp;modificationDate=1547729310041&amp;cacheVersion=1&amp;api=v2" class="confluence-embedded-file"><img src="https://api.media.atlassian.com/file/367423ee-421e-4a7f-8e10-89e9bac22bc1/image?height=320&amp;client=39c19f19-0665-40de-b84a-bd1202c131b6&amp;token=eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiIzOWMxOWYxOS0wNjY1LTQwZGUtYjg0YS1iZDEyMDJjMTMxYjYiLCJhY2Nlc3MiOnsidXJuOmZpbGVzdG9yZTpmaWxlOjM2NzQyM2VlLTQyMWUtNGE3Zi04ZTEwLTg5ZTliYWMyMmJjMSI6WyJyZWFkIl19LCJleHAiOjE1NDk1Njg5ODUsIm5iZiI6MTU0OTU2NTYyNX0.Qa_SZe5yFW9B0wuMlq8cO7liJK3FHUks4oe6_ui2jXk" height="250" /></a></span>

*<span style="color: rgb(128,128,0);"><span style="color: rgb(0,0,255);">main.js ( reformats the mochawesome JSON result file into multiple, prettier, HTML files )</span></span>*

**<span style="color: rgb(255,0,255);">Stop Node Job</span>**
-------------------------------------------------------------

-   <span style="color: rgb(0,0,0);">triggered by the **Run Tests** job ( even if the upstream job fails )
    </span>
-   <span style="color: rgb(0,0,0);">stops the **Run Node** job</span>
-   <span style="color: rgb(0,0,0);">Groovy System shell script</span>

<span style="color: rgb(153,153,153);">*import jenkins.\**</span>

<span style="color: rgb(153,153,153);">*import jenkins.model.\**</span>

<span style="color: rgb(153,153,153);">*Jenkins.instance.getItemByFullName("Run Node").getLastBuild().doStop();*</span>

### **Last Automation Execution**

Detailed Report (contains all the tests, including the prerequisites as well as duplication for some of the business scenarios)

<a href="http://5.135.75.75:8888/job/Run%20Tests/ws/detailedReport.html" class="external-link">http://5.135.75.75:8888/job/Run%20Tests/ws/detailedReport.html</a>

Business Report (contains only the business scenarios)

<a href="http://5.135.75.75:8888/job/Run%20Tests/ws/businessReport.html" class="external-link">http://5.135.75.75:8888/job/Run%20Tests/ws/businessReport.html</a>

(5.135.75.75 credentials : admin / 7fb9189bbda9494f8dc8507d440be783)

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [main.js](attachments/137789441/324567082.js) (text/javascript)
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [main.js](attachments/137789441/352026642.js) (text/javascript)
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [main.js](attachments/137789441/324468743.js) (text/javascript)

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
