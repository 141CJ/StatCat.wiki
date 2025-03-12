
These are the variables which can be used in the output array in your config.

For example, 
```output = [ "{desktop}" ]``` will print the name of your current desktop environment or window manager.

### Available Variables for the Output Array:

- **{os}**: Prints your OS/Linux distribution
- **{hostname}**: Prints the hostname of your computer
- **{cpu}**: Prints the name of your processor
- **{packages}**: Prints the number of installed packages
- **{package_manager}**: Prints your package manager
- **{flatpak}**: Prints flatpak package count
- **{kernel}**: Prints your Linux kernel version
- **{terminal}**: Prints the terminal emulator you're using
- **{uptime}**: Prints the uptime (how long your computer has been on)
- **{username}**: Prints your username
- **{shell}**: Prints the shell your terminal is using
- **{desktop}**: Prints the current desktop environment/window manager
- **{free_mem_kb}, {free_mem_mb}, {free_mem_gb}**: Prints the amount of unused memory in either KB, MB, or GB
- **{used_mem_kb}, {used_mem_mb}, {used_mem_gb}**: Prints the amount of used memory in either KB, MB, or GB
- **{total_mem_kb}, {total_mem_mb}, {total_mem_gb}**: Prints the total amount of memory in either KB, MB, or GB
- **{total_storage}, {free_storage}, {used_storage}**: Prints your free, total, and/or used storage in GB
- **{ip}**: Prints your local IP
