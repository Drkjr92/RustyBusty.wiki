Welcome to the RustyBusty wiki! 

This development is being done on a windows machine utilizing the Windows Subsystem for Linux (WSL). 

To build this binary, you need to compile for a bare metal target such as `thumbv7em-none-eabihf` 

`cargo build --target thumbv7em-none-eabihf` 

Alternatively you can compile it for the host system by passing additional linker arguments:

`# Linux
cargo rustc -- -C link-arg=-nostartfiles`

`#Windows
cargo rustc -- -C link-args="/Entry:_start /SUBSYSTEM:console`

`#macOS
cargo rustc -- -C link-args="-e __start -static -nostartfiles"`

**Note**
This binary expects various things, such as a stack is initialized when the `_start` function is called. So for any real use of such a binary, more steps are required. 


## More details coming soon ;)
