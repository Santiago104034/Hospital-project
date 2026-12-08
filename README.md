# Social Network in C

A university project written in C to practice data structures and file handling through a basic social network that runs in the terminal.

## Features

- Add, search for and remove users.
- Create follower connections between users.
- Display and filter user lists.
- Load users and relationships from text files.
- Export data to a CSV file.
- Practice queue operations.

## Main files

- `Red_social.c`: main program and menu.
- `Net.c`: network and data structure implementation.
- `Net.h`: public types and function declarations.
- `friends.txt` and `red.txt`: example input files.

## Build and run

With GCC installed, a typical build command is:

```bash
gcc Red_social.c Net.c -o social_network
```

Run `./social_network` on Linux or macOS, or `social_network.exe` on Windows if built with that filename. The menu is in Spanish.

## What this project covers

Pointers, structs, dynamic memory, user relationships, queues and text file input/output. This is an academic exercise, not a production social media platform.
