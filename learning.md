# devicetree specification
- [chapter 1](#chapter1)
- [chapter 2](#chapter2)
- [chapter 3](#chapter3)
- [chapter 4](#chapter4)
- [chapter 5](#chapter5)
- [chapter 6](#chapter6)

## chapter1
introduces the architecture being specified by DTSspec
### definitions
- dtb  
    devicetree blob, compact binary representation of the devicetree
- dtc  
    device compiler, an open source tool used to create dtb files from dts file
- dts  
    devicetree syntax, a textual representationof a devicetree consumed by the dtc


## chapter2
introduces the devicetree concept and describes its logical structure and standard properites
### 2.1 overview
- a devicetree is a tree data structure with nodes
- nodes describe the device in a system, each node has property/value paris and exactly noe parent expect for the root node
### 2.2 struct and conventions
1. node-name@unit-address
    - node-name, component specifies the name of the node
    - unit-address, component of the name is specific to the bus type on which the node sits
    - generic names recommendation
    - path names, /node-name-1/node-name-2/node-name-N, root path is /
2. properties
    - with a name and a value , describe the characteristics of the node,
    - property name, specify a unique string prefix
    - property value, is an array of zero or more bytes that contain information associated with property, empty, u32, u64, string, prop-encode-array, phandle, stringlist
    - standard properities
        - compatible
        - model
        - phandles
        - status
        - #address-cells and #size-cells
        - reg
        - virtual-reg
        - ranges
        - dma-ranges
        - dma-coherent
        - dma-noncoherent
        - name
        - device-type
3. interrupts and interrupt mapping
## chaptere3
specifies the definition of base set of devices nodes required by DTSspec-compliant devicetree
1. root node
    - /
        - #address-cells
        - #size-cells
        - model
        - compatible
        - serial-number
        - chassis-type, form-factor of the system, destop, laptop, convertible, server, tablet
2. /aliases node
    - /aliases, defines noe or more alias properties
    - property value specifies the full path to a node in the devicetree
    - a client program can look at the /aliases node and determine the alies refers
3. /memory node
    - /memory, required for all devicetree and describes the physical memory layout for the system
        - device-type, shall be memory
        - reg
        - initial-mapped-area
        - hotpluggable
4. /chosen node
    - /chosen
        - bootargs
        - stdout-path
        - stdin-path
5. /cpus node
    - /cpus
        - required for all devicetree, represent the system cpus
        - #address-cells
        - #size-cells
6. /cpus/cpu* nodes
    - /cpus/cpu*
        - device-type, shall be cpu
        - reg
        - clock-frequency
        - time-frequency
        - status
        - enable-method, one or more strings that define the method to release this cpu
        - cpu-relases-addr
        - power-isa-version
        - power-isa-*
        - cache-op-block-size
        - reservation-granual-siz
        - mmu-type, mpc8xx, ppc40x, ppc440x, ppc476, power-embedded, powerpc-classic, power-server-stab, power-server-slb, none
        - tlb properties
        - L1 propetries
        - multi-level and shared cache nodes
## chapter4
describes device bindings for certain classes of devices and specific devices types
1. Miscellaneous properties
    - clock-frequency
    - reg-shift
    - label
2. serial devices
    - clock-frequency
    - current-speed
3. network devices
4. power isa open pic interrupt controllers
5. simple-bus

## chapter5
specifies the DTB encoding of devicetree
```c
struct fdt_header
free space
memory reservation block
free space
structure block
free space
strings block
free space
```
1. struct fdt_header
```c
struct fdt_header
{
    uint32_t magic;             // shall be 0xd00dfeed
    uint32_t totalsize;         // the total size in bytes of the devicetree data structure
    uint32_t off_dt_struct;     // offset in bytes of the structure block form the beginning of the header
    uint32_t off_dt_strings;    // offset in bytes of the strings block for the beginning of the header
    uint32_t off_mem_rsvmap;    // offset in bytes of the memory reservation block form the beginning of the header
    uint32_t version;           // version of the devicetree data structure
    uint32_t last_comp_version; // lowest version of the devicetree data structure with which the version used is backwards compatible
    uint32_t boot_cpuid_phys;   // physical id of the system's boot cpu
    uint32_t size_dt_strings;   // length in bytes of the string block section
    uint32_t size_dt_struct;    // length in bytes of the structure block section
}
```
## chapter6
specifies the DTS source language
1. DTS files should end with .dts
2. dts sources files can include a DTS file, include files should end with .dtsi, /include/ "file.dtsi"
3. file layout
```dts
/dts-v1/;
[memory reservation]
    / {
        [propery definitions]
        [child nodes]
    };
```
    - /dts-v1/; identify the file as a version 1 DTS
    - /memreserve/ <address> <length> 
