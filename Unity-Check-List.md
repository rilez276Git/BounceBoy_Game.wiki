# Project Organisation #
This wiki will outline how the unity project is organised and structured.

This will include; 
- File and project structure.
- Naming conventions.
- Asset packages.

## Unity Version ##
2022.1.7f

## Project Type ##
3D (Built-In Render Pipeline)

## Project Naming ##
When we create a new project we call it build +1 previous build

![Build_Image](https://github.com/user-attachments/assets/4db2c264-5270-4242-922c-992008c86d95)
>Example of build name. Next build would be build 5


## Required Packages ##

### Cinamachine ###
The Unity Project uses Cinemachine. You have to install the Asset Package by going into your unity scene < Window < Package Manager

This will open the Package Manager window. Under the tab "Packages : In Project" open the drop down bar and select "Unity Registry".

Then in the search bar type "Cinemachine" and install the Package.

This will be vital as some of the source code pulls from this camera package.

![Cinemachine](https://github.com/user-attachments/assets/d8c056b4-6028-4be1-88b9-82d2c3177a0b)
> Cinemachine Package

### Universal RP ###
The Unity Project uses Universal RP. You have to install the Asset Package by going into your unity scene < Window < Package Manager.

This will open the Package Manager window. Under the tab "Packages : In Project" open the drop down bar and select "Unity Registry".

Then in the search bar type "Universal RP" and install the Package.

Then follow the steps in the video below to properly set up Universal RP. The textures in this project will all appear bright pink unless this package is installed and correctly set up. 

https://www.youtube.com/watch?v=zZbcg-7JdaU&ab_channel=MichaelsGameLab

![Universal RP](https://github.com/user-attachments/assets/5b6c954d-13b4-4e73-8be8-0b5929001aa0)
> Universal RP Package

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

## Folder Organisation ##

The main folders are divided into:
- Assets
- Materials
- Scripts

![folder](https://github.com/user-attachments/assets/bdfc02e1-0325-4850-90ef-5fbbb0713712)
> Example above


### Assets Folder ###
All 3D model assets, levels, characters.

![assets](https://github.com/user-attachments/assets/681b7817-ba6c-4b9a-b1a4-fbdb13d390a2)
> Example of 3D assets inside Assets folder


### Materials Folder ###
All materials and textures used in game.

![materials](https://github.com/user-attachments/assets/ee803bc5-9583-437b-a403-89db319881a6)
> Example of Materials inside Materials folder

### Scripts Folder ###
All scripts are to be stored here.

![scripts](https://github.com/user-attachments/assets/cbcb2b50-41c1-44e6-96a2-8c737aa0d0fb)
> Example of Scripts inside Scripts folder


## Poly Count ##
The following is a rough guide for polycount reference (all numbers in tris):

- Bounce Boy: 7,500 - 10,000 (Currently at 7584. Poly count may increase during future bounce physics testing).
- RTS Canon: 2500 (Achieves smooth rounded silhouette).
- Tank: 2,500 (Divert most tris into tank tracks. This achieves nice curving silhouette and clean deformation during animation).
- Turret: 250 (No deformation needed. Save tri count in this area).
 


## Texture Sizing ##
Texture set sizing is as follows:

- Bounce Boy: 2042x2042
- RTS Canon: 2042x2042
- Tank: 2042x2042
- Turret 2042x2042






