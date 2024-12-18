# x86-64 Multiboot2 Bootloader - Technical Specification

## 1. System Architecture Overview

### 1.1 Architectural Transition Diagram
```mermaid
stateDiagram-v2
    [*] --> ProtectedMode32bit : Initial Boot
    ProtectedMode32bit --> MultibootValidation
    MultibootValidation --> CPUIDCheck
    CPUIDCheck --> LongModeCheck
    LongModeCheck --> PageTableSetup
    PageTableSetup --> PagingEnable
    PagingEnable --> GDTLoad
    GDTLoad --> LongMode64bit : Transition Complete
    LongMode64bit --> KernelExecution
    
    state Failure <<choice>>
    MultibootValidation --> Failure : Invalid Multiboot Header
    CPUIDCheck --> Failure : CPUID Unsupported
    LongModeCheck --> Failure : Long Mode Unavailable
    
    Failure --> [*] : Halt CPU
```

### 1.2 Memory Management Architecture
```mermaid
graph TD
    L4[L4 Page Table] --> |Points to| L3[L3 Page Table]
    L3 --> |Points to| L2[L2 Page Table]
    L2 --> |Maps| PhysicalMemory[Physical Memory Segments]
    
    subgraph "Paging Hierarchy"
    L4
    L3
    L2
    end
```

## 2. Boot Sequence Detailed Specification

### 2.1 Initialization Checks

#### 2.1.1 Multiboot2 Validation
- **Validation Mechanism**: 
  - Compare EAX register against magic number `0x36d76289`
  - Ensures bootloader is invoked by Multiboot2 compliant loader
- **Error Handling**: 
  - Error Code: `M`
  - Halt on validation failure

#### 2.1.2 CPUID Instruction Support
- **Detection Method**:
  - Attempt to toggle ID bit in EFLAGS register
  - Verify bit modification capability
- **Error Handling**:
  - Error Code: `C`
  - Halt if CPUID unsupported

#### 2.1.3 Long Mode Capability
- **Verification Process**:
  1. Use CPUID function `0x80000000` to check extended function support
   2. Invoke CPUID function `0x80000001`
   3. Inspect Feature Flags (EDX register)
   4. Check Long Mode bit (Bit 29)
- **Error Handling**:
  - Error Code: `L`
  - Halt if Long Mode unavailable

## 3. Paging Configuration

### 3.1 Page Table Structure
- **Levels**: 4-level paging
- **Page Size**: 2 MiB per page
- **Table Entries**: 512 entries per table
- **Flags Configuration**:
  ```
  Flags: 0b10000011
  - Bit 0: Present
  - Bit 1: Read/Write
  - Bit 2: User/Supervisor
  - Bit 7: Page Size (2 MiB)
  ```

### 3.2 Memory Mapping Strategy
- Linear mapping of first 1 GiB of physical memory
- Identity mapping (virtual = physical addresses)

## 4. Control Register Configuration

### 4.1 CR3 Register
- Stores base address of L4 Page Table
- Enables page table walk mechanism

### 4.2 CR4 Register
- Set Physical Address Extension (PAE) flag
- Enables 64-bit paging structures

### 4.3 EFER MSR (Model Specific Register)
- Set Long Mode Enable (LME) bit
- Activates 64-bit execution mode

## 5. Global Descriptor Table (GDT)

### 5.1 GDT Structure
```
[0x0000000000000000] - Null Descriptor
[0x00AF9A000000FFFF] - 64-bit Code Segment
```

### 5.2 Descriptor Flags
- Descriptor Type (Bit 44)
- Present Flag (Bit 47)
- Long Mode Code Descriptor (Bit 53)

## 6. Error Reporting Mechanism

### 6.1 Screen Memory Error Display
- **Memory Address**: `0xB8000` (Text Mode Video Memory)
- **Format**: `ERR: X`
  - `X`: Error Code Letter
  - Immediate visual feedback on boot failure

## 7. Performance Characteristics

### 7.1 Memory Footprint
- Page Tables: 12 KiB (3 * 4 KiB)
- Stack: 4 MiB
- Minimal runtime overhead

### 7.2 CPU Cycle Complexity
- O(1) page table setup
- Constant-time transition to long mode

## 8. Compatibility Requirements

### 8.1 Minimum CPU Features
- x86-64 architecture
- CPUID instruction support
- Long mode capabilities
- Multiboot2 compliance

## 9. Potential Future Enhancements
- Dynamic memory map parsing
- ACPI table discovery
- Extended error reporting
- Multiple memory region support

## 10. Development Recommendations

### 10.1 Toolchain
- Assembler: NASM (Netwide Assembler)

### 10.2 Debugging Strategies
- Use debug symbols
- Emulator testing (QEMU)
- Serial port logging
- Minimal kernel for validation

## 11. Known Limitations
- Identity mapping only
- Static 1 GiB memory mapping
- No dynamic memory management