# Welcome to the Arduino_API_Requests wiki!
Here you will find all the answers to the questions or problems you may face during your journey through the clouds, or more specifically, the Arduino IoT Cloud. I will try and make this as descriptive and non-exhaustive as possible, so if you encounter any bugs or quirks, feel free to shoot me a message and I will try and include a fix, and its associated wiki entry.

## What can I find here?
You can find a result of all of my efforts in becoming more familiar with the Arduino IoT Cloud API. I have found the official documentation to be a bit misleading at times, and the recommended API requests to be a bit inconsistent. You can find sample code files that allow you to make various API requests to the Arduino IoT Cloud, including creating, deleting, updating and modifying the following entities:
- dashboards
- things
- variables (or, properties)
- devices, and
- the interrelationship between them

I have taken the liberty of assuming you found the original documentation a bit vague, as I did, so this repo is designed to be as simple as I could make it. 

## Where do I go from here?
As far as you wish to! This repo is intended to be a starting point, and the using it you can try and implement some API requests into an application of your own.

Feel free to contact me regarding any queries you may have. 

<p align="center">
<img width="600" src="https://user-images.githubusercontent.com/69996751/201330573-1375ae3f-c52f-4acb-b74a-29a4f87b109b.png">
</p>

## Creating a new Flutter Project
To create a new Flutter project while specifying the domain name, I've found the best command to be the one given used below:
```
$ flutter create --pub my_notes_app --org com.my_domain
```
The app files are populated inside a newly created directory specified by the ```--pub``` tag (for e.g., inside the ```my_notes_app``` folder). Remember that the names for both the domain as well as the app name has to be in all lowercase, and without spaces. 

## List of used libraries
The application uses libraries that enable the addition of switches, sliders and buttons, and some additional functionalities, like enabling making ```http``` requests. They would need to be installed through Flutter, if not present already, and then imported into your code. In a new terminal, run the following commands: 
```
$ flutter pub add syncfusion_flutter_gauges
$ flutter pub add syncfusion_flutter_sliders
$ flutter pub add switcher_button
$ flutter pub add led_bulb_indicator

# these allow to use HTTP resources
$ flutter pub add http    
$ flutter pub add shared_preferences
$ flutter pub add flutter_secure_storage
```
These will add line like this to the package's ```pubspec.yaml``` file.
```yaml
dependencies:
  syncfusion_flutter_gauges: ^20.3.57
```


