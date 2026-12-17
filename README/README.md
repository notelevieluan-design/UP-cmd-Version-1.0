# UP command prompt V1.0

## Description

### What does the program do?
It performs basic CMD commands, for example:

1. creating and deleting folders
2. creating and deleting files
3. among others...

There are also customization commands (extra commands) available!
For example:

changing the CMD theme, among others...

### What was it built with?
It was built using Batch (a language already installed on Windows).
I chose this language because the Windows Command Prompt (CMD) already uses it, which made creating this project easier.

### Why was it built?
I created this project to bring together everything I knew about batch scripting and to test my skills!

## Installation instructions

### How to install?

Click on "Code," then click on "Download ZIP."

This will download a folder containing all the files and subfolders essential for the program to function.

Extract the folder, and you're all set!

<NOTICE! Moving the "UP command prompt" folder won't cause any issues, but you must not move the "UP manager" folder from its current location!>

### How do I execute it?

open the "prompt.bat" file inside the "UP command prompt" folder

## How do I use the program?

### commands:
```bash
clean: clean the screen
ef: entry in a folder
mf: make a folder
cf: make a file
dfi: delete a file
df: delete a folder
theme: change the color
title: change the title from the window
```
## Source code:

### Warning! This code is being shown for feedback purposes only! It is not intended for use by anyone!

```notepad

@echo off
title UP command prompt
color a

echo UP command prompt - V.1.0
echo starting...

for /d /r C:\ %%a in ("UP command prompt*") do (
cd /d "%%a"
)

cd UP manager

set "limite=%cd%"

cls
echo UP command prompt - V.1.0
echo.
echo.

goto prompt

:prompt
set "command="
set /p "command=%cd% >>"

if /i "%command%"=="clean" (
cls
echo UP command prompt - V.1.0
echo.
echo.
goto prompt
) else if /i "%command%"=="ef" (
goto ef
) else if "%command%"=="" (
goto prompt
) else if /i "%command%"=="mf" (
goto mf
) else if /i "%command%"=="cf" (
goto cf
) else if /i "%command%"=="dfi" (
goto dfi
) else if /i "%command%"=="df" (
goto df
) else if /i "%command%"=="theme" (
goto theme
) else if /i "%command%"=="title" (
goto titulo
) else if /i "%command%"=="help" (
echo clean: clean the screen
echo ef: entry in a folder
echo mf: make a folder
echo cf: make a file
echo dfi: delete a file
echo df: delete a folder
echo theme: change the color
echo title: change the title from the window
) else (
echo COMMAND INVALID!
echo type "help" for see the valid commands
)

goto prompt

:ef

set "caminho="
set /p "caminho=folder: "

cd /d "%caminho%" 2>nul

if errorlevel 1 (
echo folder not found!
goto prompt
)

echo %cd% | findstr /i /b /c:"%limite%" >nul

if errorlevel 1 (
echo you cannot access folders before "%limite%"
cd /d "%limite%"
)

goto prompt

:mf
set "nome="
set /p "nome=folder: "

if "%nome%"=="" goto prompt

dir /b /ad | findstr /x /c:"%nome%" >nul

if not errorlevel 1 (
    echo this folder already exists
    goto prompt
)

mkdir "%nome%"

goto prompt


:cf
set "arquivo="
set /p "arquivo=file: "

if exist "%arquivo%" (
    echo this file already exists!
) else (
    type nul > "%arquivo%"
)

goto prompt

:dfi
set "arquivo="
set /p "arquivo=file: "

if exist "%arquivo%" (
    del "%arquivo%"
) else (
    echo file not found!
)

goto prompt

:df
set "pasta="
set /p "pasta=folder: "

if exist "%pasta%\" (
    rmdir "%pasta%"
) else (
    echo folder not found!
)

goto prompt

:theme
set "theme="
set /p "theme=code: "

color %theme%

goto prompt

:titulo
set "titulo="
set /p "titulo=title: "

title %titulo%

goto prompt
```
## Thanks for reading!

Thank you for reading and testing the program! I plan to update it using your ideas for commands and the feedback you’ve provided!
