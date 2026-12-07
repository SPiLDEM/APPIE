# Appie

**Appie** is a Windows application developed using C# that allows users to relocate application files to another drive or directory without breaking their existing functionality.

By utilizing Windows CMD commands such as `robocopy` and `mklink`, Appie transfers application files while maintaining the original directory path through symbolic links. This allows applications to continue accessing their files as if they were still in their original location.

## Features

- **Application File Relocation** – Move application files to another drive or directory.
- **File Copying** – Uses `robocopy` to efficiently copy application directories while preserving their structure and file attributes.
- **Symbolic Link Creation** – Uses `mklink` to redirect the original directory path to the new location.
- **Functionality Preservation** – Maintains the original directory reference so applications can continue accessing relocated files.
- **Automated Process** – Executes Windows CMD commands through a C# application to simplify file relocation.

## How It Works

Appie combines file copying and symbolic linking to relocate application directories.

1. **Select Application** – Specify the application directory to relocate.
2. **Choose Destination** – Select the target drive or directory.
3. **Copy Files** – Appie executes `robocopy` to transfer the application files.
4. **Create Symbolic Link** – Appie uses `mklink` to create a symbolic link pointing from the original directory to the new location.
5. **Access Application** – The application can continue accessing its files through the original directory path.

## Technologies Used

- **C#** – Primary programming language
- **Windows CMD** – Command execution
- **Robocopy** – File and directory copying
- **Mklink** – Symbolic link creation

## Requirements

- Windows operating system
- .NET runtime compatible with the project
- Appropriate permissions to create symbolic links
- Sufficient storage space on the destination drive

## Important Notes

- Appie is designed for Windows environments.
- Some applications may require additional configuration or may not work correctly after relocation.
- Applications should be closed before relocation to prevent file access conflicts.
- Always back up important files before relocating applications.
- Symbolic link creation may require administrator privileges or the appropriate Windows permissions.

## Project Status

This project was developed as a C# application to explore Windows file management, command-line automation, and symbolic link functionality.

## License

Add your preferred license here if you intend to distribute the project publicly.
