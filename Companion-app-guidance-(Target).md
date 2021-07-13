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

