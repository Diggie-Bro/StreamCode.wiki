Let's talk about StreamCode's unique stream rule!
```
I_am_tag|I_am_param->I_am_return::I_am_perform
```
<img src="https://github.com/Diggie-Bro/StreamCode/blob/main/img/CamScanner%2011-26-2020%2019.25_1.jpg?raw=true" height="300">

---

### `[return]::A >> [param]->B`
`A` should return value to pipeline, so you can return value in [return] as writing variable name.   
Also, `B` should load data from pipeline, so you can make parameter in [param] as writing variable name.  
**Remember, form of `[return]` should correspond with `[param]`**  

> #### example  
```
name::name = run input("What's your name?") >> name->run print("Hello, " + name)
```
> you can also use this form like this:  
> `[return]::A >> [param]->[return]::B` => this stream return [return].  

---

### `A >> B >> [tag]|C`
In this stream, process `C`'s name is [tag]. So, if you want to use process C again, you can just write like this.  

`A >> B >> [tag]|C >> [tag]`  

It'll work well, but **Remember, this tag doesn't have C's param and return.** You should write `[param] and [return]`. 
It is very important to StreamCode, because this formation'll be used in **IF and LOOP**  

> #### tip
> General Form of Process: `[tag]|[param]->[return]::[operation]`  
> General Form of Stream: `[tag]|[return]::A >> [tag]|[param]->[return]::B >> [tag]|[param]->[return]::C`  

---

#### `[streamname] := [param]->[return]::A >> [param]->[return]::B >> [param]->[return]::C`
You can save stream to variable stream. Also you can load that stream in another stream like `A >> [streamname] >> B`.  
When you save stream to variable, the first process should have `[param]->[return]`, like **function**.

> #### example
> This is wrong, guess why :D
> ```
> hello_name := name->filtered_name::filtered_name = "Hello, " + name >> filtered_name->run print(filtered_name)
> username::username = run input("What's your name?") >> hello_name
> ```
> The answer is "hello_name's parameter doesn't correspond with stream's return variable name"  
> **Replace 'hello_name' as hello_name's stream.**
> ```
> username::username = run input("What's your name?") >> name->filtered_name::filtered_name = "Hello, " + name >> filtered_name->run print(filtered_name)
>```
> As you can see, this stream has grammar error. So, you should keep in mind that you should check `variable stream`'s
> parameter correspond with `main stream`'s return value.