# BUILDING LIBCURL

### Whats cURL?

If you have never heard of curl before you might be wondering what it is any why its part of this project. Curl is a widely used library that handles web based data transfers. Taking the wording straight from curl: "Curl is a command line tool for transferring data specified with URL syntax". Basically the reason it is in this project is to help simplify some of the requests used to fetch webpages (ie, the char/list).

### Step 1 - Download

The first step is to download a fresh copy of cURL. The main download page for cURL is [curl.haxx.se/download.html](https://curl.haxx.se/download.html)
Since the start of this project a newer version of cURL has come out (7.53.1). You can go ahead and use the latest version or you can choose to use the version this project was created with (7.52.1). If you choose to use the latest version just know that i cant guarantee it will work the same, but it most-likely will be just fine. I dont know how long this link will be available, but here is the [direct link to cURL-7.52.1.zip](https://curl.haxx.se/download/curl-7.52.1.zip)

### Step 2 - Extract

Once the file is download you need to extract the contents somewhere that you have write privilege too. I strongly recommend extracting to somewhere like your Downloads or Documents folder. That way you wont have to worry about any of these next steps failing from lack of permissions or have to run them all as administrator or anything like that. When setting mine up i extracted mine to "C:\Users\[username]\Downloads\curl-7.52.1". 

Once extracted you should be able to go open the folder and see a bunch of files like below:

![curl-7.52.1](http://imgur.com/4p6zjpB.png)

As you can see from the image above, you should have a folder in there called "winbuild". Open this folder so you are now looking at something like this:

![winbuild](http://i.imgur.com/LlMN3gZ.png)

### Step 3 - Building

**_I strongly recommend you open up the file called "BUILD.WINDOWS.txt" and read it. It tells you exactly how to build curl and all the different options you can add. If you dont want to open that file and read it then i will continue to go over exactly how i set it up._**

First thing you need to do is open a Visual Studio Command prompt, if you are using visual studios 2015 it should be called the Developers Command Prompt. This is not the regular command prompt, so dont make that mistake. To locate the Developers Command Prompt on my computer i just had to go to the start menu > Visual Studios 2015 > and click on "Developers Command Prompt for VS2015". 

When it opens it should look exactly like the regular command prompt except the title reads "Developers Command Prompt for VS2015".

Now you need to browse to the winbuild directory you were just in. If you extracted curl to the downloads like i recommends you would type something like "cd c:\Users\[username]\Downloads\curl-7.52.1\winbuild".

Once you are in the "winbuild" directory, all you need to do now is type "nmake /f Makefile.vc mode=dll" and let it run through the process of creating everything! 

You should see something like this when it first starts to build curl, try to remember what it displays in the spot i underlined as that is the name of the build folder its creating:
![nmake](http://i.imgur.com/2zp4Nr4.png)

_**NOTE: make sure you build curl for x86 (32bit) NOT for x64 (64bit)! If you followed these directions you shouldnt have to do anything, it will automatically build to x86. Do no change any of the settings to build it x64, it will not work with this project if its x64**_

### Step 4 - Finishing

The build shouldnt take too long. After about 30 seconds or so it should be done. You can close the Developers Command Prompt at this point as it is no longer needed. Go back to your file explorer and go to the main curl folder. There should be a folder called "Build" in this folder, open it. You should have a few folders in the Build directory, for example here are the folders in mine:

![build dir](http://i.imgur.com/MrrryP5.png)

If you notice, the folder name of the top folder matches the text i underlined in the previous step: "libcurl-vc-x86-release-dll-ipv6-sspi-winssl".

Open the folder that matches the text from the command prompt and verify that the folder contains 3 sub-folders: bin, includes, and lib. These are your directories you have to include in the project. 

This next part is optional but i like to copy the entire folder and move it directly to my c:\ drive. So the path to curl is just "C:\libcurl-vc-x86-release-dll-ipv6-sspi-winssl\" instead of "C:\Users\[username]\Downloads\curl-7.52.1\build\libcurl-vc-x86-release-dll-ipv6-sspi-winssl\". But again, this is completely optional. You can leave it in the original folder, it doesnt make any difference whatsoever.


### Step 5 - BuildMacros.props

Now that you have curl downloaded and installed the last thing you need to do is edit the projects BuildMacros.props file to have the correct paths in it. Using my paths as an example, i told you that i moved the folder from the build directory to my C:\ directory. So my BuildMacros.props looks like this:

* `<CURL_INCLUDE>C:\libcurl-vc-x86-release-dll-ipv6-sspi-winssl\include</CURL_INCLUDE>`
* `<CURL_LIB>C:\libcurl-vc-x86-release-dll-ipv6-sspi-winssl\lib</CURL_LIB>`


## DONE!
