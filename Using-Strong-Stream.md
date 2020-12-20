Let's talk about StreamCode's unique stream rule!
```
I_am_tag|I_am_param::I_am_perform
```
<img src="https://github.com/Diggie-Bro/StreamCode/blob/main/img/CamScanner%2011-26-2020%2019.25_1.jpg?raw=true" height="300">

  
> note: return value was deprecated.

### The Structure
- tag: The name of process
- parameter: input values of process(function)
- perform: Working code.

compare with function
``` python
def <tag>(<parameter>):
    <perform>
```

---

### `A >> [param]::B`
Process `A` should return value to pipeline, so you can write `return [value]` on A's perform.   
Also, Process `B` should load data from pipeline, so you can make parameter in [param] as writing variable name.  
**Remember, form of `return [value]` should have same type of variables with `[param]`**  

> #### example  
```
{ 
    name = ("What's your name?")=>(input)
    return name
} >> name::("Hello, " + name)=>(print)
```
> when you use multiline perform code, you should wrap perform code by '{}'.

---

### `A >> B >> [tag]|C`
In this stream, process `C`'s name is [tag]. So, if you want to use process C again, you can just write like this.  

`A >> B >> [tag]|C >> [tag]`  

It'll work well, but **Remember, this tag doesn't have C's param and return.** You should write `[param] and [return]`. 
It is very important to StreamCode, because this formation'll be used in **IF and LOOP**  

> #### tip
> General Form of Process: `[tag]|[param]::[operation]`  ( wrap {} if `[operation]` is multiline.
> General Form of Stream: `[tag]::A >> [tag]|[param]::B >> [tag]|[param]::C`  

---

#### `[streamname] := [param]::A >> [param]::B >> [param]::C`
You can save stream to variable stream. Also you can load that stream in another stream like `A >> [streamname] >> B`.  
When you save stream to variable, the first process should have `[param]`, like **function**.