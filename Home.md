
### Keep Exchange Simple, Stupid! 

KESS is a Powershell TUI for Exchange management. I created it as an effort to streamline my daily administrative tasks as well as to become fluent in Powershell. It includes most of the common administrative tasks that may or may not be included in ECP. It is incredibly useful for accomplishing administrative tasks that aren't available in ECP, only work properly in Internet Explorer, or are too complex to perform quickly in Powershell. 

KESS is a work in progress and I will make additions when I have the time. The code isn't pretty, but it works. KESS has been tested using Powershell on the local server as well as through Powershell Web Access. The output is slightly different in each, which is something I'll be working to standardize. 

To use KESS:
Add the scripts to a folder on your server and run "Exchange.ps1"
Run the "Setup" option to add the reset password to the organization management role group. 
Enjoy exploring the program! 

Note: Most of the options have been completed, but there are a few holes here and there. I will work on those when I have the time. 

### *USE AT YOUR OWN RISK!*

Most of commands have proper input validation, but not all. As with any new utility, it is strongly suggested that you test on a non-production server. This utility has been used on production servers without issue, but there is certainly a chance you can find a way to break something if you work hard enough at it. 

