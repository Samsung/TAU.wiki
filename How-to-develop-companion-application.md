## How to import and build tempalte app
1. Run Tizen SDK
2. Import Template '[Video.wgt](https://raw.githubusercontent.com/Samsung/TAU/tau_1.2/tools/mde/Video.wgt)'
3. Choose Tizen Project
4. Choose 'Archive file' (global service): Template Video.wgt
5. Choose your profile and Tizen version
6. Fix your codes
7. Choose 'Build Signed Package'
8. The wgt file will be generated

## App Folder Structure
1. Template 'Video.wgt'
2. The host and client resources are simply packged in a single wgt file
3. The host resource is running on Tizen devices and the client resource is running on Web Browser of any remote devices
4. Please refer to 'Sample Code' below for more details.

## Sample Code
1. App configuration (Package ID is OZBS6gG8Jl in this example)

   **confix.xml**
   ``` xml
   <?xml version="1.0" encoding="UTF-8"?>
   <widget xmlns:tizen="http://tizen.org/ns/widgets" xmlns="http://www.w3.org/ns/widgets" id="http://yourdomain/Single" version="1.0.0" viewmodes="maximized">
     <tizen:application id=OZBS6gG8Jl.Sample" package="OZBS6gG8Jl" required_version="6.0"/>
     <content src="client.html/>
   </widget>
   ```

2. Host Resource (Package ID is OZBS6gG8Jl in this example)
   The Javascript libraries are provided by template 'Video.wgt' to communicate between host and (remote) clients.

   **index.html**
   ``` html
   <head>
   </head>
   ```
   **js/main.js**
   ```js
   ```

3. Client Resource (Package ID is OZBS6gG8Jl in this example)
   The Javascript libraries are provided by template 'Video.wgt' to communicate between host and (remote) clients.
   **shared/res/client/client.html**
   ``` html
   <head>
   </head>
   ```
   **shared/res/client/js/client.js**
   ```js
   var devicePubSub =
   ```
