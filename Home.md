# Overview
**TermuxRC is an app to simplify the Termux experience on Android.** You don't need to clone your workspace, which makes Termux more cumbersome (`termux-setup-storage`), but just perform a simple TermuxRC-server installation and download TermuxRC for Windows. That's it. Nothing else.

Besides the fact that you can use simulated FTP access, you can use templatizers, console and other features that we don't yet know ourselves.

## How it works?
TermuxRC is written entirely in JavaScript using the Node.js and Electron software platform. 

The devices communicate using the WebSocket protocol. The user sends a command, the Android device processes and executes the command, then sends the result of the execution. Everything is very simple, but convenient. Convenient for both a beginner and an experienced user.

File transfer is done using binary arrays. The file is converted into a binary array on the user side, then the output data is already collected on the Android device and processed according to the instructions.

Perhaps TermuxRC will not give all the advantages over CLI, but it fulfills most of its functions 100%.
