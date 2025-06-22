
## 🫒 The basics

The app file format is **.ox**, which stands for "*O*liveE*x*ecutable". Its a ZIP disguised as this custom format.

The OS needs the file to be unzipped in order to detect it, it is made of a simple file structure.

On entry of the file, you will need an ```@manifest.oman```, an text-based file, which the OS needs to have in order to display the applications.

---

#### The file structure of @manifest.oman

```
@#[app]
id = "com.example.myapp"
name = "MyApp"
version = "1.0.0"
author = "YourName"
description = "A simple OliveOS demo application."
icon = "/source/assets/icon.png"

@#[runtime]
entry = "app.ox"
args = ""
working_directory = "/source/app/"
permissions = "filesystem, network"

@#[ui]
type = "windowed"
width = "800"
height = "600"
resizable = "true"
fullscreen = "false"
invisible = "false"
```

| Properity | Accepted values |
| ------ | ------ |
| id | The ID of the application, usually something like `com.app.net` |
| name | The name of your application to be displayed in the app window |
| version | (Not used yet) The version |
| author | (Not used yet) App author |
| description | (Not used yet) App description |
| icon | The path to the app´s icon relative from the @manifest file. |
| entry | (Not used yet) |
| args | (Not used yet) Command line arguments to be ran when app is started |
| working_directory | The directory where @app.oman is located |
| permissions | (Not used yet) |
| type | Self explanatory, valid choices `windowed`,   ``fullscreen`` or `background` | 
| width & height | the initial size the app should start in |
| resizable | If the app should be resizable |
| fullscreen | If the app accepts fullscreen mode |
| invisible | If the app should not be visible nor in the start menu nor the taskbar, and only accessible via command prompt or explorer, an example of such app would be `nano.ox` |