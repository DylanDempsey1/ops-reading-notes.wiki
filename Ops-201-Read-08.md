# Ops 201 Read 08

## Windows Registry

The Windows Registry is a database where Windows and many programs store their configuration settings. You can edit the registry yourself to enable hidden features and tweak specific options. These tweaks are often called “registry hacks.”

The Windows registry is a collection of several databases. There are system-wide registry settings that apply to all users, and each Windows user account also has its own user-specific settings.

On Windows 10 and Windows 7, the system-wide registry settings are stored in files under C:\Windows\System32\Config\ , while each Windows user account has its own NTUSER.dat file containing its user-specific keys in its C:\Windows\Users\Name directory. You can’t edit these files directly.

But it doesn’t matter where these files are stored, because you’ll never need to touch them. When you sign in to Windows, it loads the settings from these files into memory. When you launch a program, it can check the registry stored in memory to find its configuration settings. When you change a program’s settings, it can change the settings in the registry. When you sign out of your PC and shut down, it saves the state of the registry to the disk.



Source:

[howtogeek.com](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/)