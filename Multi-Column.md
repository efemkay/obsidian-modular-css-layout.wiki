## Example Cases
### Multi Column Callout with Sub-Callout
To create a callout within a multi-column callout, indent the sub-callout with another angle bracket (>) like below.
> But make sure to use only single angle bracket to separate between sub-callouts
```
> [!multi-column]
> 
>> [!note]+ Title
>> {content}
>
>> [!warning]+ Title
>> {content}
>
>> [!todo]+ Title
>> {content}
```

<img src="https://user-images.githubusercontent.com/42369515/163721524-f0bdccfa-083a-428e-9ff5-0aa60d6c6f86.png" height="450">


### Multi Column Callout with Code Blocks

```
> [!multi-column]
> 
> ```dataview
> {dataview query}
> ```
> 
> ```dataview
> {dataview query}
> ```
> 
> ```dataview
> {dataview query}
> ```
```

<img src="https://user-images.githubusercontent.com/42369515/163721299-87f51cb8-2ec7-4094-817e-fb1d5d58e0eb.png" height="450px">
