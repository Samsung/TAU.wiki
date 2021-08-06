## How to import and build template app
1. Run Tizen SDK
2. Import Template '[Video.wgt](https://raw.githubusercontent.com/Samsung/TAU/tau_1.2/tools/mde/Video.wgt)'

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-2.png)

3. Choose Tizen Project

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-3.png)

4. Choose 'Archive file' (global service): Template Video.wgt

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-4.png)

5. Choose your profile and Tizen version

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-5.png)

6. Fix your codes
7. Choose 'Build Signed Package'

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-6-1.png)

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/1-6-2.png)

8. The wgt file will be generated

## App Folder Structure
1. Template 'Video.wgt'

![](https://github.com/Samsung/TAU/blob/tau_1.2/tools/mde/c-1.png)

2. The host and client resources are simply packged in a single wgt file
3. The host resource is running on Tizen devices and the client resource is running on Web Browser of any remote devices
4. Please refer to 'Sample Code' below for more details.

## Sample Code
1. App configuration (Package ID is OZBS6gG8Jl in this example)

   : For using the companion app, it have to set the <tizen:metadata key="d2dservice" value="enable"/> in config.xml

   **confix.xml**
   ``` xml
   <?xml version="1.0" encoding="UTF-8"?>
     <widget xmlns:tizen="http://tizen.org/ns/widgets" xmlns="http://www.w3.org/ns/widgets" id="http://yourdomain/Single" version="1.0.0" viewmodes="maximized">
     <tizen:application id="OZBS6gG8Jl.Sample" package="OZBS6gG8Jl" required_version="6.0"/>
     <content src="client.html"/>
     <feature name="http://tizen.org/feature/screen.size.all"/>
     <icon src="icon.png"/>
     <tizen:metadata key="d2dservice" value="enable"/>
     <name>Sample</name>
     <access origin="*" subdomains="true"></access>
     <tizen:privilege name="http://tizen.org/privilege/internet"/>
   </widget>
   ```

2. Host Resource (Package ID is OZBS6gG8Jl in this example)
   The Javascript libraries are provided by template 'Video.wgt' to communicate between host and (remote) clients.

   **index.html**
   ``` html
   <head>
     <title>Local Device</title>
     <meta charset="utf-8" />
     <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
     <script src="shared/res/client/js/socket.io.min.js"></script>
     <script src="shared/res/client/js/devicePubSub.js"></script>
     <script src="js/main.js"></script>
   </head>
   ```
   **js/main.js**
   ```js
   var devicePubSub= new DevicePubSub('OZBS6gG8Jl', onMessage);
   function onMessage(msg) {
     if (msg.type == "remote publishing") {
       // TODO: Implement your code
       console.log(`data : ${msg.data}`);
     }
   }
   devicePubSub.publish('local publishing', {data : 'topic from local device'});
   ```

3. Client Resource (Package ID is OZBS6gG8Jl in this example)
   The Javascript libraries are provided by template 'Video.wgt' to communicate between host and (remote) clients.

   **shared/res/client/client.html**
   ``` html
   <head>
     <title>Remote Device</title>
     <meta content="width=device-width, user-scalable=no" name="viewport" />
     <script src="js/socket.io.min.js"></script>
     <script src="js/jsencrypt.js"></script>
     <script src="js/devicePubSub.js"></script>
     <script src="js/client.js"></script>
   </head>
   ```

   **shared/res/client/js/client.js**
   ```js
   var devicePubSub = new DevicePubSub('OZBS6gG8Jl', onMessage);
   function onMessage(msg) {
     if (msg.type == "local publishing") {
       // TODO: Implement your code
       console.log(`data : ${msg.data}`);
     }
   }
   devicePubSub.publish('remote publishing', {data : 'topic from remote device'});
   ```
