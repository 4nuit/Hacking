## Documentation

- [Reverse Engineering on MacOS - gist](https://gist.github.com/0xdevalias/256a8018473839695e8684e37da92c25)

### Mach-O format

- https://objective-see.org/
- https://github.com/michalmalik/osx-re-101
- https://pewpewthespells.com/re/Mach-O_File_Format.pdf
- https://developer.apple.com/library/archive/documentation/DeveloperTools/Reference/Assembler/000-Introduction/introduction.html
- https://developer.apple.com/library/archive/documentation/Performance/Conceptual/CodeFootprint/Articles/MachOOverview.html

### Loader

- https://github.com/shinh/maloader
- https://blog.xpnsec.com/building-a-mach-o-memory-loader-part-1/

### Challenges

- https://reverse.put.as/crackmes/

## Tools

- https://ss64.com/mac/
- https://github.com/darlinghq/darling # Linux-native Darwin/macOS translation layer for x86
- https://github.com/kholia/OSX-KVM

### Static analysis

- `lipo ./bin -info`, `nm` : parse symbols
- `otool -L ./bin` ~ ldd : print libc calls
- `codesign --verify --verbose Terminal.app`
- `kextfind -defines-symbol __ZTV14IONetworkStack`

### Dynamic analysis

- https://lldb.llvm.org/use/map.html
- https://llvm.org/docs/CommandGuide/
- https://www.brendangregg.com/blog/2011-10-10/top-10-dtrace-scripts-for-mac-os-x.html

```bash
csrutil enable --without dtrace

sudo iosnoop # trace disk usage
sudo dtruss app # ~ strace
sudo dtruss -p <pid> -f
```

## MacOS Protections & Malware

- https://taomm.org/
- https://hadess.io/the-art-of-infection-in-macos/
- https://cocomelonc.github.io/categories/#macos
