# Project Architecture

```
.
├── build/
│   └── x86_64/
│       └── DanOs.iso           # The OS image
├── Dockerfile                  # Dockerfile used to setup build environment
├── LICENSE                     # Project License
├── Makefile                    # Makefile for building and running the project
├── obj/                        # all object files put in here
├── README.md                   # Project overview
├── src/                        # source files
│   ├── bootloader/             # bootloader source files
│   │   ├── header.asm
│   │   ├── main64.asm
│   │   └── main.asm
│   ├── kernel/                 # kernel source files
│   │   ├── includes/           # included kernel files 
│   │   │   ├── string.h
│   │   │   ├── tty.h
│   │   │   └── vga.h
│   │   ├── kernel.c            # kernel entry point
│   │   ├── string/             # string manipulations
│   │   │   └── length.c
│   │   └── tty                 # tty kernel sources
│   │       └── tty.c
│   └── linker                  # linker for building project
│       └── linker.ld
└── target/                     # configuration for the build target 
    └── x86_64/
        └── iso/
            └── boot/
                └── grub/
                    └── grub.cfg
```

# Key Files and Directories

- src/: Contains all the source code.
- docs/: Contains user guides, references, and other documentation.
- tests/: Contains test cases for the project.