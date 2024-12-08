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
│   ├── kernel/                 # kernel source files
│   │   ├── includes/           # included kernel files 
│   │   ├── kernel.c            # kernel entry point
│   │   ├── string/             # string manipulations
│   │   └── tty/                # tty kernel sources
│   └── linker/                 # linker for building project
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
- build/: Contains the built image
- target/: Contains configuration files for build process