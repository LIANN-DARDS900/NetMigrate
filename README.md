# NetMigrate
 Enterprise PC Transfer

A Windows desktop application designed to simplify secure PC-to-PC data transfer inside enterprise environments.

## Problem

In some enterprise environments, IT technicians cannot rely on classic migration methods because:

- USB and USB-C storage may be disabled by security policy
- SMB / Windows file sharing may be blocked
- Manual profile copy is slow and risky
- OneDrive placeholder files can interrupt transfers
- Technicians need a simple UI instead of complex commands

## Goal

Build a real desktop application that allows an IT technician to transfer user data from an old PC to a new PC using a simple Sender / Receiver workflow.

## Core Workflow

1. Open the app on the new PC and choose Receive
2. The receiver displays a local IP, port, and temporary PIN
3. Open the app on the old PC and choose Send
4. Enter the receiver PIN / IP
5. Select folders to transfer
6. Choose destination path on the receiver
7. Start transfer
8. Track progress, speed, ETA, logs, and errors

## Main Features

- Sender / Receiver mode
- Temporary PIN pairing
- Local network transfer only
- Resume interrupted transfers
- Retry / skip / cancel failed files
- Progress percentage
- Transfer speed
- ETA
- Current file display
- Error log
- OneDrive placeholder detection
- Long path handling
- No cloud dependency

## Technical Direction

The first MVP should use:

- Windows desktop app
- .NET / WPF or WinUI
- Local TCP or HTTP transfer engine
- Optional Robocopy mode only if SMB is available
- SQLite or JSON for transfer session logs
- Local-only security model

## MVP

The first version should include:

- Sender screen
- Receiver screen
- PIN pairing
- Folder selection
- Destination selection
- Basic transfer engine
- Progress bar
- Logs
- Retry / skip errors

## Future Ideas

- Auto device discovery
- Encrypted transfer
- Transfer profiles: Desktop, Documents, Downloads, Favorites
- Technician mode
- Migration report export
- Resume after app restart
- MSI installer
