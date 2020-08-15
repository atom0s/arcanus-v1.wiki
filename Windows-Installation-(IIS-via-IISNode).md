# Windows Installation (IIS via IISNode)

This is a quick step by step of how to setup arcanus to run under IIS via IISNode. While you can run arcanus as a stand-alone server, iisnode offers a handful of useful features to compliment Node.js in a managed environment for us. I prefer running via iisnode myself and arcanus is designed around and tested thoroughly with this setup.

# Initial Setup

  * Download and install the latest version of Node.js.
  * Download and install the latest version of iisnode. (Install the full package for your OS architecture.)
  * Ensure iisnode has been properly installed as a native module in IIS.
    * Start the Internet Information Services (IIS) Manager.
    * Choose the server from the left side list.
    * Select the main server entry.
    * On the right, select 'Modules'.
    * Ensure that iisnode is listed here as a native module. If not, add it manually.
  * Add a new website (or select an existing one) where you wish to install arcanus.
    * **Note:** Ensure this folder has proper permissions to execute from!
    * **Note:** Ensure this sites application pool has permissions to the folder.
  * Open the websites root folder within Explorer.
  * `git clone` arcanus into this websites root folder.
    * If done properly the root folder should be like:
      * _ie. C:\\inetpub\\yourwebsite\\arcanus\\_
      * _ie. C:\\inetpub\\yourwebsite\\web.config_

# Application Pool Adjustments

By default, the settings that IIS sets on the application domains for a website are not ideal for something such as iisnode to run under. You will want to change these settings.

  * Start the Internet Information Services (IIS) Manager.
  * Choose the server from the left side list.
  * Select the main server entry.
  * Select the 'Application Pools' entry under the main server.
  * Find and select the application pool for the website you are working with. (The default main site will be named 'DefaultAppPool'.)

Next, we want to edit the basic and advanced settings of the application pool.

**Basic Settings**

  * Right-click the application pool and choose 'Basic Settings'.
  * Change '.NET CLR version' to 'No Managed Code'. (Can leave this set if you need managed apps too.)
  * Change 'Managed pipeline mode' to 'Classic'.
  * Ensure 'Start application pool immediately' is checked.

**Advanced Settings**

  * Right-click the application pool and choose 'Advanced Settings'.
  * Change 'start Mode' to 'AlwaysRunning'.
  * Change 'Identity' to a user that has proper permissions to execute the Node.js module from iisnode.
  * (Optional) Change 'Idle Time-out (minutes)' to any desired time.
  * Change 'Idle Time-out Action' to 'Suspend'.
  * Change 'Maximum Worker Processes' to '1' if not already. (Depending on your type of site, you may need/want more.)

# npm & bower

Next, you will need to obtain the needed node modules and bower packages for arcanus to run properly.

  * Open a powershell terminal.
  * Navigate to the arcanus folder in the new website.
    * _ie. cd C:\\inetpub\\yourwebsite\\arcanus\\_
  * Run the command: `npm install`
  * Run the command: `bower install`

# (Optional) Advanced Setup

While iisnode does a great job hosting the arcanus framework and managing the node process(s) for us, it does have a small issue due to how application pools recycling work. IIS will automatically recycle the application and terminate/suspend it after a set idle timeout is reached. A method to help keep the site running and to initialize it immediately is called 'Application Initialization'. (This feature requires IIS 8.0 or higher to work!)

To make use of this feature, you must first install/enable it:

  * Open the Windows Server Role Manager on the server.
  * Choose 'Add Roles and Features'.
  * Select the server you are editing.
  * Select 'Server Roles' from the left list.
  * On the right, local 'Web Server (IIS)' and open the sub-lists for it.
  * Open the sub-lists for 'Web Server'.
  * Open the sub-lists for 'Application Development'.
  * Check 'Application Initialization' from the list.
  * Complete the rest of the dialogs to install the new feature(s).

Once installed, we now need to configure the new feature.

_**Note:** In order for this feature to work, your application pool **MUST** be set to AlwaysRunning as stated above in the setup steps._

  * Start the Internet Information Services (IIS) Manager.
  * Choose the server from the left side list.
  * Select the main server entry.
  * Select the website you are working on from the website list under the selected server.
  * On the right-side, under the 'Actions' menu, select 'Advanced Settings'.
    * Ensure that 'Preload Enabled' is set to true.
    * Click 'OK' to save any changed options.
  * On the websites features lists, select 'Configuration Editor' near the bottom.
  * At the top of this editor, locate the 'Section' option.
    * Navigate to 'System.WebServer'.
    * Navigate to 'applicationInitialization' under the 'System.WebServer' list.

Here we need to alter the settings of the sites application initialization. 

  * Set 'doAppInitAfterRestart' to 'False'.
  * Set 'remapManagedRequestsTo' to 'arcanus/app.js'
  * Set 'skipManagedModules' to 'True'.
  * Click 'Apply' at the top-right under 'Actions' to apply the new settings.
  * Restart the entire IIS instance.
    * On the left side, choose the main server hosting the website.
    * On the right side, under 'Manage Server' click Restart.

After the server restarts, your node instances should automatically start now for that website.

For more information on Application Initialization, see: [http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-application-initialization](http://www.iis.net/learn/get-started/whats-new-in-iis-8/iis-80-application-initialization)
