The gdb-server will run under wine with: mingw-w64-gdb
our client will be gdb-multiarch

0. launch `overlay.exe` with gdb via
```console
$ WINEDEBUG=-all wine /usr/i686-w64-mingw32/bin/gdbserver.exe localhost:12345 overlay.exe
```
1. open overlay.exe via debugger in ghidra
 right-click->Open With->Debugger
2. create new connection
 goto the "Debugger Targets" window and click the icon in the top right
3. select "IN-VM gnu gdb local debugger"
4. input your gdb-multiarch path, e.g.: `/usr/bin/gdb-multiarch`
5. exec: `file path/to/overlay.exe`
6. exec: `set architecture i386`
7. exec `target remote localhost:12345`




https://aur.archlinux.org/packages/gdb-multiarch