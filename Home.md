If you cannot start an AppX package, if it crashes, or if it's not visible although being installed, you might directly try to repair that package. 
A repair will try (as much as possible) to re-download the whole package and its dependencies through Windows Update, and then try to force again registration for all packages.
To do so, you need to run the following command : 
.\RepairAppx.ps1 -action repair *Calculator*
If the Store application is being blocked by your policies, the script will try however to overcome and download the required packages through Windows Update. 
However, if Windows Update is blocked we might not be able to fix a potential package binary corruption, except reinstalling the RTM package through Windows 10 Inbox Apps ISO. 

Register an app and its dependencies: 
If you face a per-user registration issue, either leading a package to fail for a specific user but to work for others on the same machine, or crashes/start problems but without a file corruption, you can try just to register again the application.
That step is also included in the "repair" action, but will save you time of a diagnostic and a download.
.\RepairAppx.ps1 -action register *Calculator*
 
What if I have a package corrupted but it can't (re)download
 If RepairAppX for some reason cannot force Windows Update to download a corrupted package (aka a package with confirmed corrupted on-disk files), you might try to the manual procedure below:
1.	Set the packages to the modified state with "setstate" action:
.\RepairAppx.ps1 -action setstate *calc*
2.	From now, trying to start the app will fail with the error message below: 
3.	Click on "See in Store" to try to open Microsoft Store, and click Repair button
4.	If the repair at the step 3) can't be done, reset the packages state with "resetstate" action:
.\RepairAppx.ps1 -action resetstate *calc*
List packages dependencies   
To quickly check which framework(s) are used by a package, or the opposite which package rely on a specific framework, you can use the "depends" action:
.\RepairAppx.ps1 -action depends *UI.Xaml.2.2*
Usage

You will find all usage details just running RepairAppx with no parameter as below. 
Please let us know your success or issues using this tool!
