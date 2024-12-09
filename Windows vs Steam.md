# Native Windows vs Steam Installations
There are some key differences between a native Windows install, and a Steam install
of Flight Simulator 2020 or 2024. For the purposes of this program, they revolve around the
location and structure of where custom profiles are stored.

## Native Windows
### Default Windows Install Location FS2020
For default native Windows installs, the profiles are stored in subfolders under the
path:
```
C:\Users\<USERNAME>\AppData\Local\Packages\Microsoft.FlightSimulator_8wekyb3d8bbwe\SystemAppData\wgs\000901F72B889C47_00000000000000000000000069F80140
```
where `<USERNAME>` is the name of the logged-in user.

### Default Windows Install Location FS2024
For default native Windows installs, the profiles are stored in subfolders under the
path:
```
C:\Users\<USERNAME>\AppData\Local\Packages\Microsoft.Limitless_8wekyb3d8bbwe\SystemAppData\wgs\000901F72B889C47_000000000000000000000000604CC91B
```
where `<USERNAME>` is the name of the logged-in user.

### Custom Windows Install Location
If you have performed a custom install to put the program files in another location
such as a different hard drive, you will need to manually set the profile path using
the `Custom Install Locations` button. The path specified should be to the parent folder
containing the profile subfolders. The folder will probably have a `containers.index`
file, which is an unreadable binary. **Note: DO NOT alter this file!**


## Steam
### Default Steam Install Location FS2020
For default Steam installs, the profiles are stored in files with an `inputprofile_`
prefix direcly under the path:
```
C:\Program Files (x86)\Steam\userdata\<USERID>\1250410\remote
```
where `<USERID>` is your Steam user id.

### Default Steam Install Location FS2024
For default Steam installs, the profiles are stored in files with an `inputprofile_`
prefix direcly under the path:
```
C:\Program Files (x86)\Steam\userdata\<USERID>\2537590\remote
```
where `<USERID>` is your Steam user id.

### Custom Steam Install Location
If you have performed a custom install to put the program files in another location
such as a different hard drive, you will need to manually set the profile path using
the `Select Profiles Path` button. The path specified should be to the folder
containing the `inputprofile_*` files.

