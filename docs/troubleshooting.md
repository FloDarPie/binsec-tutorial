---
id: trouble
title: "Troubleshooting" 
sidebar_position: 6
slug: ./troubleshooting
pagination_prev: null
pagination_next: null
---

import CodeBlock from "@theme/CodeBlock";

# Troubleshooting...

Uh oh, something went wrong?

Use this quick guide to resolve **BINSEC** issues. Check the summary on the right or go fast with `CTRL+F`.

## ...installing BINSEC

As the engine is quite heavy and needs several dependencies to run at full potential, so installation may fail.

:::warning BINSEC @0.11.x
Actually OCaml 5.0.0 introduced a completely new runtime system with support for shared memory parallelism and effect handlers.

This change is **breaking for BINSEC**.
Do not use an OCaml compiler with version >= 5.0.0; the last stable version is `ocaml-base-compiler 4.14.3    Official release 4.14.3`.
:::

### 1. ***OPAM***

BINSEC is developed in OCaml. This lets it rely on the `opam` manager environment.  
This package manager, tied to the OCaml ecosystem, works like *apt*, *snap* and others, but it is designed specifically for:
 - **environment** : `opam` asks you to create a virtual space (*switch*) so that each installation is isolated from the others when you install packages

This is similar to *Docker* or *Nix*, letting us easily switch between public and development Binsec versions.  
Here is a script to get a working switch in which you could play.

```bash
opam switch create binsec-remote 4.14.3     # Switch named 'binsec-remote' with compiler 4.14.3 version
opam switch binsec-remote                   # put the focus on the newly created switch
eval $(opam env)                            # load the environment
```

Then you can install BINSEC and any required libraries.

### 2. ***DUNE***

Like *OPAM*, *DUNE* is a tool for compiling OCaml projects.

It needs some special files to generate a correct executable : one `dune-project` & one/multiple `dune`.  
You can observe how these files are organised in the [source repository](https://github.com/binsec/binsec/tree/master).

Quick summary - common commands needed :

```bash
dune clean                          # remove previous local build file  
dune uninstall *plugin-name*        # specify a plugin you want to remove
dune build                          # Build default targets
dune install                        # Install packages defined in the workspace
``` 

#### A- `Dynlink.Error`

This error is usually encountered in plugin development. The error is raised by an OCaml package in charge of dynamic linking object files.

The most common cause is a name conflict, such as the one you see in the plugin tutorial:
```
$ dune installed-libraries | grep registration
```

You should observe two packages named similarly. That's the error.  
Then, a full rebuild of your plugin should solve the issue.

## ...running analysis

Common troubles depend on these factors :
 - the engine is missing a dependency
 - the command is not adapted
 - the engine needs more information

#### 1. Reinstall all the packages needed by **BINSEC**

*Refer to [installation instructions](/docs/setup/install.md).*

#### 2. Improve your command line instruction to limit the engine

These options allow you to specify limits for the engine :
 - [`-sse-timeout`](./documentation/doc_sse.md)
 - [`-sse-depth`](./documentation/doc_sse.md)
 - [``-sse-jump-enum``](./documentation/doc_sse.md)
 - [`-fml-solver-timeout`](./documentation/doc_fml.md)

Adding them to the command running the computation should restrict and eventually terminate the computation.

#### 3. Enhance the information accessible for the engine

Using the [coredump method](./tutorial-basics/p6_advanced-initialization.md) allows you to simplify the script. This gives the engine access to more data and simplifies its computation. 

## ...building analysis script

The [reference manual](references.md) has all the pieces to conceive an excellent script. Here you will find some out-of-context examples to give you an idea how to design your scripts.

##### 1. Deactivate an *assembly instruction*
```dba
replace opcode 0f ae f0 by 
end
```

##### 1.2 Deactivate a *function*
```dba
replace <puts>, <printf> by
  return
end
```

##### 1.3 Replace behavior of a function
```dba
replace <__isoc99_scanf> by
  assert @[rdi, 3] = "%s"z
  len<64> := nondet
  assume 0 < len < 50
  all_printables<1> := true
  for i<64> in 0 to len - 1 do
    @[rsi + i] := nondet as key
    all_printables := all_printables && " " <= key <= "~"
  end
  @[rsi + i] := "\x00"
  assume all_printables
  return
end
```

##### 2. Verify secret erasure
```dba
check secret erasure over <main>
```


##### 3. Run from a binary
```dba
load sections .rdata, .data from file
```

##### 3.2 Run from a coredump
```dba
starting from core
```

##### 4. Add interruption
```dba
return_address<64> := @[rsp, 8]

halt at <__stack_chk_fail>
halt at return_address
```

```dba
abort at errx, __libc_start_main, __gmon_start__, __ctype_b_loc
```

##### 5. Run the engine over all the binary
```dba
explore all
```

##### 6. Run analysis looking for a path
```dba
reach <printf> such that @[rdi, 16] = "[+] Correct key!"
then print ascii stream key<8>

cut at <printf> if @[rdi, 18] = "[-] Incorrect key!"
```
##### 7. Load a custom / adapted address table
```dba
@[stdio_IAT_VirtualAddress + 0x00, 8] := 0x3af6a37c0 as gets_s
@[stdio_IAT_VirtualAddress + 0x08, 8] := 0x3af6a4640 as __stdio_common_vfprintf
@[stdio_IAT_VirtualAddress + 0x10, 8] := 0x3af6a3cc0 as puts
@[stdio_IAT_VirtualAddress + 0x18, 8] := 0x3af6a0120 as fflush
@[stdio_IAT_VirtualAddress + 0x20, 8] := 0x3af699800 as __acrt_iob_func
```

##### 7.2 Load another adapted address table
```dba
load sections .text, .rodata,.data,.bss from file

# .plt
@[0x0000000000604208, 8] := 0x7ffff7f45f30 as strncpy
@[0x0000000000604210, 8] := 0x7ffff7e405a0 as puts
@[0x0000000000604218, 8] := 0x7ffff7ed8040 as errx
@[0x0000000000604220, 8] := 0x7ffff7e1de10 as printf
@[0x0000000000604228, 8] := 0x7ffff7ddffc0 as __libc_start_main
@[0x0000000000604230, 8] := 0x000000000000 as __gmon_start__
@[0x0000000000604238, 8] := 0x7ffff7e02bc0 as exit
@[0x0000000000604240, 8] := 0x7ffff7df0400 as __ctype_b_loc
```
##### 8. Alter variables and symbols / Create variables and symbols
```dba
exit<64> := @[rsp, 8]

stdin_p<64> := 0
```
##### 9. Simple example
```dba
starting from <magic> # set the entrypoint to the function symbol 'magic'

esp := 0xffffccf1     # arbitrarily concretize the stack pointer

# arbitrarily concretize and set the return address of the function
return_address<32> := 0x0804812b
@[esp, 4] := return_address

# save the initial value of the function argument passed through the stack
arg<32> := @[esp + 4, 4]

# exploration goal and actions
reach return_address such that al <> 0 then print arg
cut at return_address
```
