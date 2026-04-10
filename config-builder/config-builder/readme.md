# Config Builder

A web interface to create config files for traffic generator

![image](../readme-images/config-builder.png)

# Usage

Double-Click on index.html or host the files on a webserver or `python -m http.server 8000`

# Functionality

- Create a new config file
- Load existing config file
- Manually edit the json in the textarea

# Options

## Settings

- logfile: Save the output in a given log file
- command: Run a `cmd /c` command at program start
- url: Load configs at the following URL (the settings at the URL will have higher priority over existing config settings)
- MOTD (Message of the Day): Print a message at the top of the Dashoard (for world-building what you want this program to masquerade as)
- Log Level: The verbosity of output (default = INFO)
- Dashoard: Use a live dashoard to display traffic statistics (default = true). Only reason to set this to false is if you plan to make have this run in the terminal.

## UDP Listen

- Port: The port to listen on
- Acks: Do you want the program to reply back to every packet received with something from payloads section? (default = false)

## UDP Send

- IP: The IPv4 address to send packets to
- Port: The port to send packets to
- Freq-ms: How often in milliseconds should it send packets
- srcport: Optional specifiy a source port

## TCP Listen

- Port: The port to listen on
- Acks: Do you want the program to reply back to every packet received with something from payloads section? (default = false)

## TCP Send

- IP: The IPv4 address to send packets to
- Port: The port to send packets to
- Freq-ms: How often in milliseconds should it send packets
- srcport: Optional specifiy a source port

## Payloads

- type: the type of payloads. Note: all payloads are loaded into memory once at the start of the program.
  - string: A normal unicode string
  - base64: Provide the payload as base64. Useful if your payload contains binary data
  - file: load the payload from a file
  - fetch: load the payload from a address on the internet. Useful if you don't want the payload on the disk.
