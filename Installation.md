Now that you have a little bit of information about what ModernRift can do, let's create our first program. The first step is installing ModernRift to your system.

**Note: Once ModernRift has exited its testing stage and is fully released, this installation process will be a lot simpler and easier to do. Until then, you have to manually install ModernRift onto your computer and tell your project to use it.**

**Note: I am assuming you have Visual Studio 2022 installed and are using it to create your project.**

# Downloading the Package
The first step of installing ModernRift is downloading the package. To do this, you will need to go to the ModernRiftCore releases page. You can access that [here](https://github.com/RiftEngine/ModernRiftCore/releases/latest). Click this link, then download the `.nupkg` file to your computer desktop.

![image](https://user-images.githubusercontent.com/87948250/209753904-3be62543-66a5-4dbc-94da-210ecfea4f74.png)

Now, create your project in Visual Studio 2022. There are plenty of tutorials for this online, so I won't go over these steps. Make sure to select `Console App` as your template.

# Adding the Package to Your Project
Finally, you have to add the package to the project. Just follow the steps and you shouldn't have any trouble.

First, right-click on your project name in the Solution Explorer on the right. You should see a popup that looks like this:

![image](https://user-images.githubusercontent.com/87948250/209754232-a3d8b56f-599a-4660-92ec-cdf955b5d126.png)

Click `Manage NuGet Packages...` to open a tab that looks like this:

![image](https://user-images.githubusercontent.com/87948250/209754336-9e7af6a3-fc37-436f-bda5-e0c7ded2064a.png)

Up at the top right, click the little gear icon. This will open a new window titled `Options`, with the `Package Sources` tab open. 

![image](https://user-images.githubusercontent.com/87948250/209754421-ab54246a-305a-412c-8bf1-657dad253d7e.png)

In the top menu bar, press the green plus icon. This will create a new package source.

In the `Name` field of the package source, type in `ModernRift`. Next to the source field, click the `...` button and select your desktop folder (or whichever folder you downloaded the `.nupkg` file to). 

Now, click `Update`, then `OK`.

Great! You've added your desktop as a NuGet package source! This means that any `.nupkg` files on your desktop will show up in Visual Studio. 

But...

They aren't there!

In the top right, do you see the dropdown that says `nuget.org`? 

![image](https://user-images.githubusercontent.com/87948250/209754822-2cd3f6ea-452a-4b83-90b2-8fd1da54f7d1.png)

Click the dropdown, and select `ModernRift`. Finally, go to the `Browse` tab, make sure `Include prereleases` is checked, and press the refresh button.

![image](https://user-images.githubusercontent.com/87948250/209754898-fd17c828-aa31-4625-9b98-3333e1a43b70.png)

Excellent! Select Rift.ModernRift.Core and then click `Install`. You will see a prompt asking you to accept the license agreement. Nobody ever reads those, so just pretend you did by clicking `I Accept`. 

![image](https://user-images.githubusercontent.com/87948250/209755075-5f8c5dc3-58c7-489f-be08-12f4252a1ba8.png)

That's it! You're done with installing ModernRift! That wasn't too hard, was it?