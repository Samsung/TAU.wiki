# Prerequisite

1. Prepare needed OS
   * Ubuntu(recommended) or Windows

2. Install Tizen SDK
   * https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/installing-tv-sdk.html

3. Create Samsung certificates
   * https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/creating-certificates.html

4. How to develop companion app
   * https://github.com/Samsung/TAU/wiki/How-to-develop-companion-application

# Set up TV Target

1. Connect between Linux PC and TV using Usb to Enternet

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/t-1.png)

2. Setup IP address on Linux PC
   1. When Usb to Ethernet is connected, new network device appeared. Setup the IP address as shown below.

   2. Set the IP with "192.168.250.1"
   
   ![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/t-2.png)

3. Connect the sdb on host linux PC
      * In the TV target, sdb related features are enabled by default, and the default IP is set to "192.168.260.260".
      ```bash
      $ sdb connect 192.168.250.250
      $ sdb root on
      $ sdb shell
      ```

# Make App Package

1. Run Tizen SDK
2. Import attached wgt file

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-2.png)

3. Choose Tizen Project

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-3.png)

4. Choose 'Archive file' (global service) : [Video.wgt](https://raw.githubusercontent.com/Samsung/TAU/tau_1.2/tools/mde/Video.wgt)

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-4.png)

5. Choose your profile and Tizen version

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-5.png)

6. Fix your codes.

7. Choose 'Build Signed Package'

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-6-1.png)

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-6-2.png)

8. The wgt file will be generated.

# Install & Launch MDE Framework

1. MDE F/W : [DeviceHome.wgt](https://raw.githubusercontent.com/Samsung/TAU/tau_1.2/tools/mde/DeviceHome.wgt)
``` bash
# Log in to your Samsung account on TV and execute the following commands
$ sdb root on
# Install MDE F/W
$ sdb install /PATH/TO/DeviceHome.wgt
# Launch MDE F/W
$ sdb shell app_launcher -s QKatUa7aon.Service
```

# Launch Device Home
1. Connect the mobile to the same Wi-Fi network to which the TV is connected
2. [Host Web Brower] Load http://www.devicehome.net in web browser and input your Samsung account logged in TV.

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/3-1.png)

3. [Host Web Brower] Choose available Tizen device

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/3-2.png)

4. [Host Web Brower] Device home is loaded

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/3-3.png)

# Install & Execute App
1. Install Sample App
```bash
$ sdb root on
# Forward device home server port from host device to emulator
$ sdb forward tcp:9000 tcp:9000
# Install app
$ sdb install /PATH/TO/Video.wgt
```

2. [Host Web Brower] Click the 'Video' icon in device home

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/4-2.png)

3. [Host Web Brower] Play video and click 'Play on Tizen Screen'

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/4-3.png)

4. [TV Target] The cooking video is synchronously played on Tizen screen.

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/4-4.png)

# Run Debugging Tool
1. Run in TV console
```bash
(HOST)$ sdb shell
# Run debugging tool for app logs
(TV)$ dlogutil -v threadtime CHROMIUM
```