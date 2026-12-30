# Textfield resizes window

Resize a GUI window using its textfields, and be able to change the window title and icon.

![Textfield resizes window dark mode.](https://github.com/user-attachments/assets/8edbf45e-42bb-4f38-ac1a-a26f7728cf2c)

## Built with

- [FlatLaf](https://formdev.com/flatlaf/)
- [Maven](https://maven.apache.org/)
- [Packr](https://github.com/libgdx/packr) (From v1.4.0 to v1.6.0)

## Installation

### Windows

1. Download the ```exe``` file in the [releases page](https://github.com/Synthird/textfield-resizes-window/releases/latest).
2. Run the file and proceed with installation.

- If you get a message saying that the ```exe``` file might be malicious, click more info and the run anyway button.
  - The ```exe``` is not malware. So, it's safe to install.

### Linux

#### Distributions that support rpm packages (E.g: Fedora)

1. Download the ```rpm``` file in the [releases page](https://github.com/Synthird/textfield-resizes-window/releases/latest).
2. Use your package manager on the ```rpm``` file to install.

For e.g: If your distribution uses the ```dnf``` package manager, you type this in the terminal:

```bash
sudo dnf install ./textfield-resizes-window-1.11.0-1.x86_64.rpm
# Replace the "1.11.0" part with the version number you installed.
# This command only works if you're in the same folder as the rpm file.
```

#### Distributions that support deb packages (E.g: Debian)

1. Download the ```deb``` file in the [releases page](https://github.com/Synthird/textfield-resizes-window/releases/latest).
2. Use your package manager on the ```deb``` file to install.

For e.g: If your distribution uses the ```apt``` package manager, you type this in the terminal:

```bash
sudo apt install ./textfield-resizes-window_1.11.0_amd64.deb 
# Replace the "1.11.0" part with the version number you installed.
# This command only works if you're in the same folder as the deb file.
```

### Any operating system (Running the jar file)

1. Download a [JDK](https://whichjdk.com/) if you haven't already.
    - **Recommended:** Use [Eclipse Adoptium Temurin JDK](https://adoptium.net/) version 25 or over since that is what is used for this project.
2. Download the ```jar``` file from the [releases page](https://github.com/Synthird/textfield-resizes-window/releases/latest).
3. Execute the jar file.

## Running the source code

1. Download a [JDK](https://whichjdk.com/) if you haven't already.
    - **Recommended:** Use [Eclipse Adoptium Temurin JDK](https://adoptium.net/) version 25 or over since that is what is used for this project.
2. Clone this repository.
3. Go into your cloned repository in the terminal.
4. Run the command:

```bash
./mvnw compile exec:java "-Dexec.mainClass=io.github.synthird.App"
```

## License

This repository contains the MIT license. You must give credit if you fork the repository or copy the source code. Even if you copy a small piece of the code.
