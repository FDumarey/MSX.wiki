# How to write Fusion-C with Visual Studio Code

## Install Visual Studio Code

Just install Visual Studio code the normal way.

## Add the gramar for C++ and Z80 Assembler

This is easy since there there are existing extensions available. Just install them using the marketplace:
![image](https://user-images.githubusercontent.com/54222564/204130410-54cd563d-c873-45aa-afb5-fcf5292e310d.png)

![image](https://user-images.githubusercontent.com/54222564/204130423-3c91a935-dc20-4a2a-8ed7-c391d9078f18.png)


## I made some custom tasks for VS-Studio

Just add this paragraph in the tasks.json location:
![image](https://user-images.githubusercontent.com/54222564/204130489-e63f4c4f-5df1-4cb0-937f-bced86a4930b.png)


`
{
            "label": "Compile Fusion-C programm",
            "type": "shell",
            "command": "cd \"${fileDirname}\"; compil.bat ${fileBasename}"
        }
`

## Don't forget to change C++ settings to include the default library and header path:

![image](https://user-images.githubusercontent.com/54222564/204130567-71f49a1c-4180-4322-b3a0-88328ba04d95.png)
