# Project Organisation #
This wiki will outline how the unity project is organised and structured.

This will include; 
- File and project structure.
- Naming conventions.
- Asset packages.

## Project Naming ##
When we create a new project we call it build +1 previous build

![Build_Image](https://github.com/user-attachments/assets/4db2c264-5270-4242-922c-992008c86d95)
>Example of build name. Next build would be build 5


## Required Packages ##

### Cinamachine ###
The Unity Project uses Cinemachine. You have to install the Asset Package by going into your unity scene < Window < Package Manager

This will open the Package Manager window. Under the tab "Packages : In Project" open the drop down bar and select "Unity Registry".

Then in the search bar type "Cinemachine" and instal the Package.

This will be vital as some of the source code pulls from this camera package.

![Cinemachine](https://github.com/user-attachments/assets/d8c056b4-6028-4be1-88b9-82d2c3177a0b)
> Cineamachine Package

## Unity Project Hierachy ##

When creating a game object in the hierarchy we always create an empty mesh and nest all components underneath. 
The name of the empty mesh should clearly outline the purpose of the object.

![hierarchy](https://github.com/user-attachments/assets/20b6dba7-dde0-4d90-bf83-16303462b9ee)
> The highlighted component above is an empty game object.

We always attach our scripts and components to the empty mesh. 

![Empty_Mesh](https://github.com/user-attachments/assets/27089f9e-b831-4019-8f06-85c2f3b77ea1)
> Scripts and components attached to the empty mesh as shown above. 


## Scene Layout ##

When Working in Unity scene always ensure the viewport is in perspective mode (as opposed to isometric).

Always use the default scene lighting unless otherwise specified in level design plan.

![scene](https://github.com/user-attachments/assets/1ff7327e-49d8-47ce-91f8-79f4995cbd60)
> Example workspace view shown above.





