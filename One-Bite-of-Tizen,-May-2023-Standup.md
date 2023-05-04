
## How to start Tizen <img src="https://user-images.githubusercontent.com/14328614/230441502-eeae6df0-ac32-4f8d-b1f1-30a2270880bb.png" width=30 />

- [Samsung Developers](https://developer.samsung.com/tizen/get-started/installation.html): developer.samsung.com/tizen

  <img src="https://user-images.githubusercontent.com/14328614/236115996-5abd3d38-05fe-4c0c-a391-5bcf754fdf4f.png" width="800" />

- [Tizen .NET Github](https://github.com/Samsung/Tizen.NET/): github.com/Samsung/Tizen.NET/

  ![image](https://user-images.githubusercontent.com/14328614/236115790-ffb0d46b-17bc-4950-aebd-450da8b3395b.png)



## You need 3 things in your hands
<img width="460" alt="image" src="https://user-images.githubusercontent.com/14328614/236269800-6fa40c44-dd53-4c5c-b22b-e96e946483b4.png">

- Visual Studio 2022
- **Visual Studio Tools for Tizen**
- Tizen SDK

## Installing Visual Studio Tools for Tizen
**Visual Studio Tools for Tizen** is a Visual Studio extension that helps the development of Tizen applications by linking the Visual Studio IDE with the Tizen SDK.

Take the following steps to install Visual Studio Tools For Tizen:

1. In the Visual Studio menu, select **Extensions > Manage Extensions**.

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure2.png" width="800" >

2. Click **Online** on the left menu and search **"Tizen"** in the search bar on the top-right corner.

3. Download **Visual Studio Tools for Tizen**.

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure3.png" width="600" >

4. Close Visual Studio, the installation will start automatically.

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure4.png" width="600" >

5. When the VSIX installer window appears, click **Modify**. The install may take several minutes. When finished, **Close** the window.

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure5.png" width="400" >

## Installing Tizen SDK
Tizen SDK is a collection of essential software tools for Tizen application development. It includes:

- Package Manager
- Emulator Manager
- Certificate Manager
- Device Manager
- ...

The following steps show how to install Tizen SDK through Visual Studio:

1. Start Visual Studio. On the Visual Studio menu bar, select **Tools > Tizen > Tizen Package Manager**. Tizen SDK installer window will pop up shortly.

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure6.png" width="800">

2. Click **Install new Tizen SDK**, and click **I Agree** if you accept the license agreement. 

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/installation-on-windows-7.jpg" class="image-size-2" width="400">
    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/installation-on-windows-8.jpg" class="image-size-2" width="400">

3. Set an empty folder path for Tizen SDK. Then, click **Next** to start the installation of Tizen SDK. It will take a few minutes.

    <div class="alert alert-warning">
      <b><i class="fas fa-exclamation-triangle"></i> Warning</b>: An unexpected error may occur if there is an empty space within the installation path of the SDK. Make sure there is no space in the path.
    </div>

      <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/installation-on-windows-9.jpg" class="image-size-2" width="400">

4. If you can run the Tizen SDK tools on the Visual Studio menu bar **Tools > Tizen**, the installation is complete.

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure6.png" class="image-size-3" width="800">

    <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure9.png" class="image-size-3" width="400">

Installing TV emulator is provided under the **Extension SDK** tab.

  <img src ="https://d3unf4s5rp9dfh.cloudfront.net/Tizen_doc/Installation_Figure10.png" class="image-size-2" width="400">

## For the CLI Lovers

Tizen Workload is at:
https://github.com/Samsung/Tizen.NET/tree/main/workload/scripts

```
~$ Invoke-WebRequest 'https://raw.githubusercontent.com/Samsung/Tizen.NET/main/workload/scripts/workload-install.ps1' -OutFile 'workload-install.ps1'
~$ .\workload-install.ps1
```

Tizen Baseline SDK: http://download.tizen.org/sdk/Installer/Latest/

## Next Up
How to set the TV to developer mode

https://developer.samsung.com/smarttv/develop/getting-started/using-sdk/tv-device.html