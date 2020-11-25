Now, let's start to code with **StreamCode**.
```
main := run input("hello, world");
```

# Introduction
<img src="https://github.com/Diggie-Bro/StreamCode/blob/main/img/CamScanner%2011-25-2020%2022.23_1.jpg?raw=true" width="500"/><br>
StreamCode's code structure is simple. It consists of Stream and Process. Look at the drawing.<br>
As compared with *to-do list*, Process is 'to-do', and Stream is sequence of process. 

## Stream basic form: `A >> B >> C` (A, B, C are process)
This is our basic form of StreamCode. `A` is input process of stream. `B` is filter, and `C` is output process.   
Stream should include at lease one process. The stream will be run following LTR(Left To Right) rule. 

<hr>

Main Stream should be only one, and it follows this structure:

`main := stream;`

Simple, right? Also, stream can be split to several stream. It is called "VarStream"looks like this:

`streamname := stream;`

Of course, this stream can be called by main stream as streamname.

**Process** is more simple. It is just codes that perform operation. For example, `A`, `B`, `C` Process's grammar will be developed later. So we will use *Python* as substitute.