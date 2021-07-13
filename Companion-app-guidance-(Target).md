# Prerequisite

1. Prepare needed OS
   * Ubuntu(recommended) or Windows

2. Install Tizen SDK
   * https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/installing-tv-sdk.html

3. Create Samsung certificates
   * https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/creating-certificates.html

4. How to use DevicePubSub library
   * https://github.com/Samsung/TAU/wiki/How-to-use-DevicePubSub-library

# Set up TV Target

1. Usb to Ethernet 을 이용하여 Linux PC와 TV 연결

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/t-1.png)

2. Linux PC IP 설정
   1. Usb to Ethernet 을 연결하면 network 장치가 하나 더 생기는데 아래와 같이 IP를 설정해 줍니다.
   2. IP는 192.168.250.1로 설정
   
   ![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/t-2.png)

   3. sdb 연결 (host linux PC에서 수행)
      * TV Target에서는 기본적으로 관련 기능이 활성화 되어 있고, default IP는 "192.168.250.250"으로 설정되어 있음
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

5. Fix your codes.
6. Choose 'Build Signed Package'

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-6-1.png)

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-6-2.png)

7. The wgt file will be generated.

# Install & Launch MDE Framework

1. MDE F/W : [DeviceHome.wgt](https://raw.githubusercontent.com/Samsung/TAU/tau_1.2/tools/mde/DeviceHome.wgt)
``` bash
# TV에서 Samsung account 로그인 후 아래 명령어 수행
$ sdb root on
# Install MDE F/W
$ sdb install /PATH/TO/DeviceHome.wgt
# Launch MDE F/W
$ sdb shell app_launcher -s QKatUa7aon.Service
```

# Launch Device Home
1. TV 단말이 접속된 Wi-Fi 망에 모바일 접속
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