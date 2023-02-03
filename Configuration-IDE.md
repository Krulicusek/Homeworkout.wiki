# Compile and run project in Visual Studio 2022
**This project can start only at Visual Studio 2022** (older versions of VS are not supported!)
## Packages and dependencies
_**Before run and compile this project, please make sure if you have installed all required packages** (see [Application requirements](../wiki/Application-requirements) page) **for your Visual Studio 2022.**_


To modify your packages at Visual Studio 2022, please run _**Visual Studio Installer**_.

<img width="650" height="250" src="https://user-images.githubusercontent.com/73018121/215120390-93b1b40e-62b0-42d1-8237-1104db8732ca.png"/>


After that, you can choose additional packages to install and click _Modify_ Button.

<img width="900" height="800" src="https://user-images.githubusercontent.com/73018121/215121351-2a66a0a7-484d-441a-9093-52be58f0fff0.png"/>

**Required packages are selected in the picture above.**
You may need to restart your computer after installation.


***
## After preparing IDE Environment
Now, if you have installed all required packages you can [Clone](https://github.com/Krulicusek/Homeworkout.git) this repository to your local file system. Then you can open this directory in Visual Studio 2022.

<img width="650" height="400" src="https://user-images.githubusercontent.com/73018121/215122869-aabc6521-b837-451b-940e-933f60c4c31e.png"/>

You can select _Open a project or solution_ or _Open a local folder_
### Opening a project or solution
In this case, you have to select specific ***.sln** file, which are available on one of these folders:

![obraz](https://user-images.githubusercontent.com/73018121/215123316-5f81af76-6078-4b04-a9c4-d02604d12fdd.png)
### Opening a local folder
In this case, you have to select main folder of Homeworkout repository. Then you can see in Visual Studio _Solution Explorer_ something as below:

#### Structure of project repository
![obraz](https://user-images.githubusercontent.com/73018121/215118664-59e6cbb3-9c3d-4b75-b266-85d967b5a57a.png)
> (Expanded project tree)

***

## Compile and run
If you want to compile, debug or run this application, you need build solution first. You have to remember, that before that you should choose specific ***.sln** project file from folder **_HomeWorkoutBackend_** or **_HomeWorkoutFrontend_**. For testing client application (HomeWorkout Frontend) you have to compile and run HomeWorkout Backend previously.

## Run project - in few steps
### 1. Open **Visual Studio 2022** and **select folder to open** as below:
<img width="1024" height="450" src="https://user-images.githubusercontent.com/73018121/216555816-0342a049-7fd3-42ea-8fff-7701a3339201.png"/>

### 2. Configure HomeWorkout Frontend
When you have opened two *.sln files, you have to configure Frontend before run - please **right click** on **HomeWorkoutMAUI** and then **select _Set as Startup Project_**.

<img width="350" height="786" src="https://user-images.githubusercontent.com/73018121/216560855-da878f48-7e70-4d9f-8158-0b89511fb0bc.png"/>


### 3. Compile and run HomeWorkout Backend

To compile and run **HomeWorkout Backend** just click on **_Compile and run_** Button - _Windows Machine_
![obraz](https://user-images.githubusercontent.com/73018121/215127079-85d904a7-8129-48ea-8485-f3454a8a8f2b.png)

After that, you should see Console Window, and Swagger documentation:

![obraz](https://user-images.githubusercontent.com/73018121/216557404-b31ba127-e2e4-4366-beaf-0efc6f1e0ed6.png)

### 4. Compile and run HomeWorkout Frontend (client application)
**The procedure for compile and run Frontend is this same as in part 3. Just click _Run and Compile*_**

If you want open app in other platform (for eg. as Android), you have to **modify your _MauiProgram.cs_ file**

![obraz](https://user-images.githubusercontent.com/73018121/216558550-1389dc7a-3bec-4f81-a0ef-043db15545c0.png)

In this case if you want use android platform you have to uncomment/comment specific line (marked in yellow rectangle). 

*application could start on any other platform (eg. Android, iOS). This procedure is not explained in this tutorial. Please see [MAUI Tutorial](https://learn.microsoft.com/en-us/dotnet/maui/get-started/first-app?view=net-maui-7.0&tabs=vswin&pivots=devices-android).
If you want run app on other platform, please remember about [Application requirements](../wiki/Application-requirements)

### 5. Running application
If the build was successful, you should see the server console and client app running as below:

![obraz](https://user-images.githubusercontent.com/73018121/216559388-49e22b3b-9863-4224-acc0-37363d46b8ae.png)

### Default user/pass for testing: 
**Physioterapist account (user/pass):** r@k/r@k

**Normal user account (user/pass):** b@k/b@k


***
 