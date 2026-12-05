# Install Nota

## Download

Download the installer package for your platform from [GitHub Releases](https://github.com/Nota-MD/Nota/releases):

- Linux: `.deb`, `.rpm`, or `.AppImage`
- Windows: `.exe` installer

The official installer packages do not include extensions and official themes; they must be installed separately.

## Linux

For Debian / Ubuntu, use `.deb`:

```sh
sudo apt install ./Nota_0.20.0-unstable_amd64.deb
```

For AppImage, add execute permission and then run:

```sh
chmod +x Nota_0.20.0-unstable_amd64.AppImage
./Nota_0.20.0-unstable_amd64.AppImage
```

## Windows

Run the `.exe` installer.

The current Beta installer is unsigned. Windows SmartScreen may display a security warning; please confirm that the download address comes from
`github.com/Nota-MD/Nota`, then continue in the normal way provided by the system.

Windows support is still new, and the current testing scope is limited. You are welcome to submit issues, compatibility information, and suggestions at
[GitHub Issues](https://github.com/Nota-MD/Nota/issues).

## First Launch

After launching, you can:

- Create a new Markdown document
- Open an existing `.md` file
- Open a folder as a workspace
- Install dictionaries, extensions, and themes from settings

If the interface does not appear as expected, please record the operating system, installer package type, Nota version, and the complete error message.
