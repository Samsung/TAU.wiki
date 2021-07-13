# Prerequisite

1. Prepare needed OS
   * Ubuntu(recommended) or Windows

2. Install Tizen SDK
   * https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/installing-tv-sdk.html

3. Create Samsung certificates
   * https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/creating-certificates.html

4. How to use DevicePubSub library
   * https://code.sec.samsung.net/confluence/display/TIZWFC/%5BMDE%5D+How+to+use+DevicePubSub+library

# Set up TV Target

1. Usb to Ethernet 을 이용하여 Linux PC와 TV 연결
2. Linux PC IP 설정
   1. Usb to Ethernet 을 연결하면 network 장치가 하나 더 생기는데 아래와 같이 IP를 설정해 줍니다.
   2. IP는 192.168.250.1로 설정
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
3. Choose Tizen Project
4. Choose 'Archive file' (global service) : Video.wgt
5. Fix your codes.
6. Choose 'Build Signed Package'
7. The wgt file will be generated.

# Install & Launch MDE Framework

1. MDE F/W : DeviceHome.wgt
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
3. [Host Web Brower] Choose available Tizen device
4. [Host Web Brower] Device home is loaded

# Install & Execute App
1. Install Sample App
2. [Host Web Brower] Click the 'Video' icon in device home
3. [Host Web Brower] Play video and click 'Play on Tizen Screen'
4. [TV Target] The cooking video is synchronously played on Tizen screen.

# Run Debugging Tool
1. Run in TV console
```bash
(HOST)$ sdb shell
# Run debugging tool for app logs
(TV)$ dlogutil -v threadtime CHROMIUM
```