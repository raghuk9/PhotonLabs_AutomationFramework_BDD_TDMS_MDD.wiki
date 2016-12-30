Welcome to the PhotonLabs_AutomationFramework_BDD_TDMS_MDD wiki!

Download
Unzip
Open as Maven Project in Eclipse

Config
Set System Env Variable "ANDROID_HOME"=<parent folder to Tools and Platform-Tools folders>

UserConfig.java
#Set to location of framework project root
public static final String projectLocation = "D:/Photon_Framework"; 

#To run against Chrome browserLocation of Chrome Driver
public static final String chromeDriver_Desktop_Location = "D:/Photon_Framework/drivers/chromedriver.exe";

#To run on Android Device
#Set to your android home folder
public static final String sdk_location =  "C:/sdk";
#Connect Android Device to USB Port.
#Set to "adb devices" deviceid value
public static final String deviceId =  "<deviceid>";

Connect the device to Wifi
In Eclipse, from the Project Folder. Right click on "pom.xml" and "Run As" "Maven Test"

To view the reports
Open "\Photon_Framework\target\cucumber-results-agg-test-results.html"
AND
Open "\Photon_Framework\target\cucumber-results-feature-overview.html"