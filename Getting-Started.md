Now, let's start to code with **StreamCode**. 
```
main := ("hello, world")=>(print);
```

## Introduction
Welcome to StreamCode! StreamCode is **easy**, **simple**, and **stream-friendly** programming language, and it's open-source.  
In here, you'll get information about `Install`, `Code Structure`, `Hello_world`.  
> This guide is for developers, not beginner. 

## Installation
Our language doesn't work now. Stay tuned.

## Code Structure
<img src="https://github.com/Diggie-Bro/StreamCode/blob/main/img/CamScanner%2011-25-2020%2022.23_1.jpg?raw=true" width="500"/><br>
StreamCode's code structure is simple. It consists of Stream and Process. Look at the drawing.<br>
As compared with *to-do list*, Process is 'to-do', and Stream is sequence of process. 

### Stream basic form: `A >> B >> C` (A, B, C are process)
This is our basic form of StreamCode. `A` is input process of stream. `B` is filter, and `C` is output process.   
Stream should include at lease one process. The stream will be run following LTR(Left To Right) rule. 

### Stream  
Main Stream should be only one, and it follows this structure:

`main := stream;`

Simple, right? Also, stream can be split to several stream. It is called "VarStream", and looks like this:

`streamname := stream;`

Of course, this stream can be called by main stream as streamname.

### Process  
**Process** is more simple. It is just codes that perform operation. For example, `A`, `B`, `C` are all 'Process'. Process's grammar will be developed later. So we will use *Python* as substitute. You can just use code when code's line is one. But if code is multiline, you should write code in `{}` like `{ code }`.

## `HELLO_WORLD`
Here are some codes will be operated.  

- Hello World (one-process)  
`main := ("hello world")=>(print)`  
out : `hello world`

- Hello World (multi-process)  
```
main := {
    string = "hello world"
    return string
} >> string::(string)=>(print)`  
(`::` : process parameter token, return value and param value should correspond)    
out : `hello world`

- Cat  
`main := {
    in = (input)
    return in
} >> in::(in)=>(print)`  
in : `this is input~~`  
out : `this is input~~` 
```
For more examples, please visit `test` directory for more prototypes  
Thank you for reading. Happy hacking :octocat: