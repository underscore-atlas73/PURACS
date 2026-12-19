# PURACS
	The Personal Use Resource Adaptive Computer System.
A hobby operating system turned passion-project. PURACS is an operating system directed towards adaptability and "leaving no one behind" (backwards-compatability with resource and device usage). It is (currently) developed by one person.
  
This project aims to remain human. AI-assistance and usage as a tool is not frowned upon in contributions, but please refrain from acting as a ["meat-proxy"](https://meatproxy.me/).
  
### Working Name Clarification
PURACS may be referred to as System73, Sys73, SystemLXXIII, or LynXX(III) in some locations. These are all synonyms for PURACS created due to my own indecision.

# Primary Roadmap

The roadmap organizes generic functionalities into "A" (Architecture) stages. This is a general indication of the "level of legacy" a feature is. "P" (Processor) stages will be formulated and developed following the primary A stages, categorizing individual processor features and support

- [x] A name
### Basic Support (i386; A0 Stage) [1992]
- [x] Cross-Compiler Setup
- [x] Legacy VGA text-mode Display Driver
- [x] Legacy 8259 PIC Driver
- [X] Legacy PIT Sysclock
- [X] Legacy PS/2 Keyboard Driver (Basic functionality finished)
- [X] Physical Memory Manager
- [ ] "SubKernel" Shell
- [ ] Virtual Memory Manager 
- [ ] RTC Driver
- [ ] Advanced Power Management (APM)
- [ ] Dynamic Memory Allocation (Heap)
- [ ] Kernelspace Processes
- [ ] Kernel Shell
- [ ] IDE (PATA) Storage Device Driver
- [ ] FAT16, FAT32 driver
### A1 Stage (i486, i586) [1994]
- [ ] MultiProcessor Specification
- [ ] PnP Bios
- [ ] Generic PCI Parsing
### A2 Stage (i686) [1996/'97]
- [ ] Generic ACPI Parsing
### A3 Stage (x86_64) [2003]
- [x] x86_32 to x86_64 Bootstrapper (TODO: Migrate to appropriate branch, when branch exists...)

- [Scratch File (More Frequently Updated)](.org/main.org) (some formatting may be broken due to Github stripping Emacs Org files)
   
# General Planned Features
- Syscalls (custom calling convention)
- AHCI Driver
- Transition from Legacy VGA Text-Mode to linear framebuffer
- USB/3.2 Driver (xHCI)
- PCIe Parsing

# Research
It is the intent of this project to not simply stand in the shadow of those before it. While "innovation" in the typical, entrepreneurial sense is not expected, novelty and uniqueness is important.
## Research Propositions
- Optional Ring 3/Userspace Processes (By default, all threads will be in kernelspace)
- Custom ABI
- Custom Executable/Linkable Format

## Long-term Research Propositions
- POSIX emulation
- Linux subsystem
- GPU Driver porting
   
End goal: Support for processors as far back as the Intel i386 DX (On "modern" platforms; e.g. at minimum a PS/2 keyboard)
