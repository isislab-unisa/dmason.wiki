The following tutorial will guide you through the download and setup of the D-MASON project into Eclipse. Of course you can use any IDE of your choice, or no one at all. 

### Prerequisites
- [Eclipse "Mars" or newer][eclipse]
- [Subversion plug-in for Eclipse] (it should already be included in Eclipse)[svn]
- [Apache Maven] (it should already be included in Eclipse)[maven]


### Downloading DMASON as Eclipse Project
1. Open menu "File" > "Import" and select "Projects from Git" under "Git" folder
2. Select "Clone URI" and press the "Next" button
3. In the "URI" field insert "https://github.com/isislab-unisa/dmason.git"
4. Fill all fields in "Authentication" with your GitHub credentials. Than press the "Next" button
5. In "Branch Selection" view, select the branch on which you want work (master is the main branch), alternatively you can select all of them. Than press the "Next" button.
6. Press the "Next" button in the "Local Destination" view.
7. Wait until the download ends, than select "Import as general project" in "Wizard for project import" and press the "Next" button
8. Assign a name to project in "Project name" field in "Import Project" section and press "Fisish" button
9. Right-click on project > "Configure" > "Convert to Maven Project"

Now you can use DMASNON




[eclipse]: <https://eclipse.org/downloads/>
[svn]: <http://subclipse.tigris.org/>
[maven]: <https://maven.apache.org/>