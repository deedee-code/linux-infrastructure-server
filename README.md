# linux-infrastructure-server

A small infrastructure server setup for a small business named Payville Inc. This repository documents basic Linux administration tasks performed while preparing the server (user and group management, directory layout, and verification steps).

## Overview

This project contains notes and screenshots captured while setting up the Payville Inc infrastructure server. The examples show commands used to create the project directory, add users and groups, assign users to groups, and verify results.

## Prerequisites

- A Linux system (or WSL) with sudo privileges
- Basic familiarity with the shell and system administration commands

## Quick start

Run these example commands on the server to recreate the basic steps shown in the screenshots:

```bash
mkdir Payville_Inc.
cd Payville_Inc.
# create users (example)
sudo adduser andrew
sudo adduser julius
# list users
cat /etc/passwd | grep -E "andrew|julius"
```

## Screenshots

The `screenshots/` directory contains terminal images captured during setup. Below are the recorded steps and visuals:

Below is a terminal screenshot demonstrating the `mkdir` and `cd` commands used to create the `Payville_Inc.` directory:

![Infrastructure server screenshot showing mkdir and cd](screenshots/infrastructure-server.png)

### Created user accounts

![Users account screenshot](screenshots/user-andrew.png)

![Users account screenshot](screenshots/user-julius.png)

![Users account screenshot](screenshots/user-chizi.png)

![Users account screenshot](screenshots/user-jeniffer.png)

![Users account screenshot](screenshots/user-adeola.png)

![Users account screenshot](screenshots/user-bach.png)

![Users account screenshot](screenshots/user-gozie.png)

![Users account screenshot](screenshots/user-ogochukwu.png)

To view all created users the command used was `cat /etc/passwd`:

![Users account screenshot](screenshots/users.png)

### Groups

![Groupsaccount screenshot](screenshots/groups.png)

![Unassigned groups screenshot](screenshots/unassigned-groups.png)

### Assigned users to groups

![Assigned groups screenshot](screenshots/assigned-groups.png)

![Users account screenshot](screenshots/user-groups.png)

### Company directories

![Companies directories screenshot](screenshots/company-directories.png)

## Notes

- Screenshots are stored in the `screenshots/` directory.