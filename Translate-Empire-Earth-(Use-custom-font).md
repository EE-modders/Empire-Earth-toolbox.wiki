# Translate Empire Earth
You might want to translate the game into a new language, if so here are some tips to help you do that.

Translating the game may for some mean translating it entirely which would include text, voices and campaigns.\
This tutorial will **only focus on the translation of the game text** and also on **how to modify the font** used by Empire Earth.

## Step 1 : Download Resource Hacker

You can download Resource Hacker [here](https://angusj.com/resourcehacker/).\
This will be the tool we will use to translate Empire Earth by modifying the text.

## Step 2 : Setup the required files

To date the game exists in 11 languages:
* [Chinese](https://storage.empireearth.eu/localized/chinese/AoC/Language.dll)
* [Chinese Traditional](https://storage.empireearth.eu/localized/chinese_traditional/AoC/Language.dll)
* [English](https://storage.empireearth.eu/localized/english/AoC/Language.dll)
* [French](https://storage.empireearth.eu/localized/french/AoC/Language.dll)
* [German](https://storage.empireearth.eu/localized/german/AoC/Language.dll)
* [Italian](https://storage.empireearth.eu/localized/italian/AoC/Language.dll)
* [Korean](https://storage.empireearth.eu/localized/korean/AoC/Language.dll) (AoC missing, and EE translation is bad)
* [Polish](https://storage.empireearth.eu/localized/polish/AoC/Language.dll) (translation is bad)
* [Portuguese Brazil](https://storage.empireearth.eu/localized/portuguese_brazil/AoC/Language.dll) (translation is bad)
* [Russian](https://storage.empireearth.eu/localized/russian/AoC/Language.dll)
* [Spanish](https://storage.empireearth.eu/localized/spanish/AoC/Language.dll)

Select the original language you are most comfortable with from which you will create your new translation.\
If you want to improve an existing translation, if it is a minor change you can use the original language but if many changes are needed it is recommended to start from the beginning using another original language.

One the file downloaded, place it on your desktop. Then open resource hacker, click on open and select the file.\
![image](https://user-images.githubusercontent.com/32596278/157149510-f28312bd-4e49-4e6d-8c6b-41ee34424125.png)\
Once this is done you should have an interface that looks like this

![RH Lang dll open](https://user-images.githubusercontent.com/32596278/157145029-0947fb24-832e-4e84-8240-5fb8de9fc5d5.jpg)

What will interest us is "String Table", this is where all the text of the game is located.

## Step 3 : Understand the first string table (Custom Font)

A string in computer science is a sequence characters, as you can see by clicking on the first element there is a sequence of sentences associated with a number.

![RH Lang first string table](https://user-images.githubusercontent.com/32596278/157146082-1eb9cec6-a095-41ff-bb8b-4ff4dcd9b241.jpg)

The first string table tells the game the font to use, **by default you should not need to change it, unless the language you want to translate the game to does not support the default font of the game or you want to mod your game**.

For this table here are the associated fonts:

```
0, Do not change
1, Unknown probably the font to use if one of the fonts is not found
2, Font of the interface titles
3, Unknown
4, Font used by almost all the rest of the game
5, Unknown
6, Name of the language
```

## Step 4 : Translate the game

If you have understood the structure of how the Empire Earth text works (i.e. a number associated with a sentence), you are ready to translate the game!

The first thing to translate to see if it works is the first button in the game.\
Go to the string table 1888 at number 30200 and modify "Single Player" with the translation.\
Once modified, press the green button to apply the change and then make the save disk.

![image](https://user-images.githubusercontent.com/32596278/157147146-9f84baa7-1ab8-453e-b18d-e003bd8c8f6a.png)
![image](https://user-images.githubusercontent.com/32596278/157147173-624c9746-bb8b-4f2c-8e36-0d848b953eae.png)

You will end up with 2 files, Language.dll and Language_original.dll, the first is your new translated file and the second is a backup of the original file made by default by the software.  Copy the Language.dll file in the Empire Earth folder and make sure that it is not running, confirm the overwriting of the existing file and launch the game. If the translation appears congratulations, it's working!

![image](https://user-images.githubusercontent.com/32596278/157150691-5d2dd837-3ef8-4f86-9c8f-59099edf0172.png)

You can go back to the beginning of the list and translate all the tables one by one, you will notice very quickly that some of them don't need to be translated because they are composed of signs or numbers.

![image](https://user-images.githubusercontent.com/32596278/157146682-b4194d00-8bdd-4bfc-ab6c-3c5d7fc2439e.png)

## Step 5 : Translate the Lobby

Open the Empire Earth directory, go in `Data/WONLobby Resources` the files to translate are :
* _WONStatus.cfg
* _LobbyResource.cfg
* _GameResource.cfg