Welcome to the cloud wiki!
# 1. User interface consists of
	* file menu with close and logout options
	* file browsers with navigation bar on top
	* registration form
	* file transfer button below file browsers
	* and temporary info message at the bottom of window

# 2. Usage
When first started you need to login or register a new user in the rights side panel.
![reg](https://user-images.githubusercontent.com/8289909/117166342-b6232180-addf-11eb-9357-e4149c45a044.png)

Then you can star exchange files with server. Each user have 5gb of space by default.

# 3. File browser
![browse](https://user-images.githubusercontent.com/8289909/117166609-f84c6300-addf-11eb-936b-c3584f5743dd.png)

	- navigation bar
		* home button: changes current directory to user home or root, when pressed on server side
		* root change button (only for windows and client side browser): let you change hard drive
		* current directory label: show 2 above and current directories
		* progress bar on right (when any transfer in progress)

	- file browser
		Each line contains:
			* name of file or folder
			* size of file or "D" prefix for directories
			* progress bar in background (when this file currently transferring)
		On first line of each directory there is special directory marked with "..",
		you can navigate to parent directory thru it.

	- navigation
		* You can browse file system by double clicking or pressing ENTER on directory
		* To go to parent directory press BACKSPACE or double click ".." directory with 
	          correct file browser in focus
		* Pressing "home" button brings you to current host OS user home directory,
                  or to root of remote storage
		* Pressing F5 refreshes current browser view
		
# 4. File manipulation
	* to upload files or directories to server select them in left side browser and press "Upload" button below file browser.
	* multiple selection supported.
	* to download use right side browser
	* you can manipulate files using context menu
	* deleting also possible by pressing DELETE on keyboard
