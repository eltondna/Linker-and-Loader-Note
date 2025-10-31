![Link Process](./link_process.png)

每一个输入文件至少还包含**一个符号表（symbol table）** 。有一些符号会作为**导出符号**，他们在当前文件中定义并在其他文件中使用,通常都是可以在其它地方被调用的当前文件内例程的名字。其它符号会作为**导入符号**，在当前文件中使用但不在当前文件中定义，通常都是在该文件中调用但不存在于该文件中的例程的名字。

当链接器运行时，会首先对输入文件进行扫描，得到各个段的大小，并收集对所有符号的定义和引用。它会创建一个列出输入文件中定义的所有段的段表，和包含所有导出、导入符号的符号表。

利用第一遍扫描得到的数据，链接器可以为符号分配数字地址，决定各个段在输出地址空间中的大小和位置，并确定每一部分在输出文件中的布局。

第二遍会读取并重定位目标代码为符号引用替换数字地址，调整代码和数据的内存地址以反映重定位的段地址，并将重定位后的代码写入到输出文件中。通常还会再向输出文件中写入文件头部信息，重定位的段和符号表信息。

如果程序使用了动态链接，那么符号表中还要包含运行时链接器解析动态符号时所需的信息。

在很多情况下，链接器自己将会在输出文件中生成少量代码或数据，例如用来调用覆盖中或动态链接库中的例程的“胶水代码”，或在程序启动时需要被调用的指向各初始化例程的函数指针数组。

有些目标代码的格式是可以重链接的，也就是一次链接器运行的输出文件可以作为下次链接器运行的输入。这要求输出文件要包含一个像输入文件中那样的符号表，以及其它会出现在输入文件中的辅助信息。

##### 重链接
普通情况
链接器把若干个目标文件 (.o) 链接成一个最终的可执行文件 (a.out / .exe)。
最终的可执行文件里，符号表和重定位信息通常会被删掉或简化，因为执行时不再需要。

可重链接 (relocatable)
但有些场景下，我们希望链接的输出文件还能作为下一次链接的输入文件。

比如：先把一些模块链接成一个静态库 (.a)，以后再跟其他目标文件一起重新链接。

或者：中间阶段生成一个“大目标文件”，以后再和更多对象文件整合。

这种文件必须保留类似普通 .o 文件的符号表和重定位信息，这样下次链接器才能继续解析符号引用和修正地址。

举例
1. ELF 中的 relocatable file (.o)

当你用 `gcc -c foo.c` 得到 foo.o 时，它就是一个可重定位文件，包含完整的符号表和重定位表。

链接器可以直接把 foo.o 当作输入。

2. 静态库 (.a)

实际上就是一组 .o 文件打包。

链接器在用到时，会挑出其中的目标文件继续参与链接。

3. 增量链接 (partial link)

用 `ld -r` 可以把多个 .o 合并成一个更大的 .o，它仍然是 relocatable 的，后续可以再次参与链接。


一个例程或一组例程使用的所有地址都被放置在一个作为“地址池”的数组中，初始化代码将某一个机器寄存器指向这个数组，当需要时，代码会将该寄存器作为基址寄存器从地址池中加载所需指针。链接器需要由被程序使用的所有地址来创建这个数组


## Executable file 

### 1. a.out

**a.out header**:
```c
int a_magic;      // Magic Number 
int a_text;       // Text Segment Size 
int a_data;       // Data Segment Size
int a_bss;        // Unintialized data size
int a_syms;       // Symbol Table Size 
int a_entry;      // Program Entry Address
int a_trsize;     // Text Relocation Table Size
int a_drsize;     // Data Relocation Table Size
```


i.e. a Hello.c file, after compiled to a object file, will have the following section:

.text 
.data
.bss
.rodata
.comment
.debug
.relocation_text
.relocation_data
.symtab
.string

### Structure of section
1. **.relocation_text / .relocation_data**

The entry of the relocation section :
``` cpp
   struct{
      int r_address;              // Offset in section to fix
      unsigned int r_symbolnum;   // Index in the symbol table
      unsigned int r_pcrel;       // Is PC-relative ? (Function or Variable)
      unsigned int r_length;      // 0=byte, 1=word, 2=long
      unsigned int r_extern;      
      unsigned int r_baserel;     // Base relative
      unsigned int r_jumptable;   // jump table relocation ?
      unsigned int r_relative;    // relative relocation ?
      unsigned int r_copy;        // Runtime Copy ?
   }
```




so now we have compiled Hello.c and World.c -> Hello.o , World.o, we want to link them together into a executable file. What is the process be like ?

**Phrase 1: Build Layout plan and global symbol map**
The linker will do before copying any bytes
1a. Scan all the input files
- Record size of .text, .data and .bss

1b. Assign and update Base addresses for each file
```python
  next_text = 0x1000
  next_data = 0x3000
  for each file:
    file.text_base = next_text
    file.data_base = next_data

    next_text += file.text_size
    next_data += file.data_size
```
1c. Compute and update each symbol final absolute address immediately in each files' symbol table
```python
  if symbol.section == .text:
      symbol.addr = file.text_base + symbol.offset
  if symbol.section == .data:
      symbol.addr = file.data_base + symbol.offset
```

**Phrase 2: Copy sections and Apply relocation**
Now it actually builds the binary output image:
2a. Allocate output buffer (for all .text + .data)
2b. For each .o file:
    - Copy `.text` and `.data` to the correct offset (using its planned base address).
2c. Iterate through each relocation entry:
    - Use the text_base address and data_base address of that .o file
    - Patch the corresponding location in the output buffer
 
i.e. 
1. The linker reads a relocation entry: 
```c
  r_address = 0x12  // inside foo.o’s .text
  r_symbolnum = 7   // points to "bar" in foo.o’s local symbol table
```

2. It knows `foo.o’s` .text base address in output, say 0x1000.
So the actual output address to patch is:
`output_patch_addr = base_of_text(foo.o) + r_address;`

3. It looks up symbol #7 in `foo.o’s` symbol table → name `bar`.
Using the global symbol map, it finds:
`bar → 0x2000`

4. It computes the correct relocated value and writes it into the output buffer at `output_patch_addr`
   - Write 0x1012 -> function entry address of bar() at 0x2000 (instruction: call 00000000 -> call 0x1012)



### How the OS load a program file and start the process

**1. NMAGIC** 
This is the original scheme. So basically the layout looks like this 
```c
---------------------------------------------------------
| 32 Byte Headers | .text (read-only | .data (read-write|
---------------------------------------------------------
```


**2. ZMAGIC**

**3. QMAGIC**



#### More on Symbol and String Table in a.out




### ELF 

ELF file has 3 types
- Relocatable: Created by compilers and assemblers but need to be processed by the linker before running
- Executable: All relocation done and all symbols resolved except perhaps shared library symbols to be resolved at runtime.
- Share Objects: shared libraries, containing both symbol information for the linker and directly runnable code for runtime

**Structure of ELF file**

```c
----------------------------------
| ELF Header                     |
----------------------------------
| Program Header/ Section Header |
----------------------------------
| Sections / Segments            |
----------------------------------
...                             ...
----------------------------------
| Program Header/ Section Header |
----------------------------------
| Sections / Segments            |
----------------------------------
```

**1. ELF Header**
```c
   char magic[4];         //
   char class;
   char byteorder;
   char hversion;

   short filetype;
   short archtype;
   int fversion;
   int entry;
   int phdrpos;
   int shdrpos;
   int flags;
   short hdrsize;
   short phdrent;
   short phdrcnt;
   short shdrent; 
   short phdrcnt; 
   short strsec; 
```



