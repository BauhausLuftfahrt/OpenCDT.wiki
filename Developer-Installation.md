This pages is intended to enable a quick and easy introduction for new OpenCDT developers!

Just follow these steps and get startet:

#### Prerequisites:
1. **Java Development Kit**: Download and install the latest Java Development Kit at  
http://www.oracle.com/technetwork/java/javase/downloads/index.html

2. **Git:** Download and install Git (https://git-scm.com/) and a Git-client of your choice (e.g. TortoiseGIT: https://tortoisegit.org/).

3. **Eclipse:** Download the latest Eclipse Modeling tools at https://www.eclipse.org/downloads/ and save it at a path of your choice, e.g. _C:\Users\your.username\Eclipse_

#### OpenCDT:
1. **Get the OpenCDT source code:** Clone the master-branch with your Git-client from https://github.com/BauhausLuftfahrt/OpenCDT.git to a local path of your choice, e.g. _C:\Users\your.username\GIT\OpenCDT_

2. **Starting Eclipse:** Start Eclipse, choose a workspace location (e.g. _C:\Users\your.username\Workspace_) and switch to the java perspective.

3. **Importing the OpenCDT projects:** Click on _File_ -> _Import..._, choose _General_ -> _Existing Projects into Workspace_ and click next. Click on _Browse..._ and navigate to the path of your local OpenCDT repository. Now all OpenCDT projects should be listed. Select all projects except _net.bhl.cdt.common_ and _pictures_ and click on _Finish_.

4. **Setting the OpenCDT Target-Platform:** Open the preferences dialog (_Window_ -> _Preferences_) and type in the the filter text _target platform_. In the _Target definitions_ list, select the _OpenCDT Target Platform_ and click on _Apply_. The required packages for OpenCDT are downloaded now (this can take a while, time for coffee!).

5. **Run OpenCDT:** Open the project _net.bhl.cdt.client.e4_, right click on the product file (_net.bhl.cdt.client.e4.product_) and select _Run as_ -> _Eclipse Application_.