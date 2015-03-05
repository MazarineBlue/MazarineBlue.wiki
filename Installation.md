Installing the application is as simple as unzipping, after the requirements are installed. So in most cases all you need to is unzipping the compressed file.

Running MazarineBlue is as simple as opening the included MazarineBlue.bat file. This will give you a dosbox and a Graphical User Interface allowing you to select a file with instructions to run. Here you select a file and sheet to execute or schedule for execution.

# Installation of ChromeDriver
ChromeDriver is a separate executable that WebDriver uses to control Chrome. It is maintained by the Chromium team with help from WebDriver contributors. If you are unfamiliar with WebDriver, you should check out their own Getting Started page.
Follow these steps to setup your tests for running with ChromeDriver under Windows:

1. Ensure Chromium/Google Chrome is installed in a recognized location ChromeDriver expects you to have Chrome installed in the default location for your platform. You can also force ChromeDriver to use a custom location by setting a special capability.
2. Download the ChromeDriver binary for your platform under the downloads section of this site
3. Help WebDriver find the downloaded ChromeDriver executable
  - Depending if you are using a 32 or 64 bits version of Windows, create a directory called “Webdriver” in your “Program Files” or “Program Files (x86)” directory. 
  - Copy the file “chromedriver.exe” to this directory
  - Add “C:\Program Files\Webdriver” or “C:\Program Files (x86)\Webdriver” to your PATH environment variable. 
4. Restart Windows !!

