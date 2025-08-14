```
 ____         __  __
| __ ) _   _ / _|/ _| ___ _ __
|  _ \| | | | |_| |_ / _ \ '__|
| |_) | |_| |  _|  _|  __/ |
|____/ \__,_|_| |_|  \___|_|
```
1:
I noticed that the buffer size was given by the assemly code sub $0x60, %rsp.
This meant that the size of the buffer was 96 bytes, so I filled up the buffer with 88 bytes of garbage,
then I set the last 8 bytes to be the memory address of the lights function.
2:
The same logic applies to filling the buffer and changing the memory address, but for 2, I needed to give a function
certain paramters. I noticed that the code asked for my cookie, so I converted it to little endian. Also, the function
had a struct that needed 4 numbers greater than 20, so I passed in 4 integers. Addiontionally, I passed in an extra 8
bytes of garbage before I gave in the cookie and the ints because I needed padding so I could overwrite the return address
3:
For 3, we use 96 bytes. The first few bytes refer to our converted assembly code, and the last 16 bytes refer to the
address of rbp and and memory location of test exploit after getbuf was called. This way, the buffer will run our machine
code then return back to normal processing.

4:
To calculate the last line: get rdi(in decimal) add 240 then convert to hex then little endian
