In normal case, we can use:<br />
```echo isset($Variable) ? $Variable : 'Default Message';``` 

But, in with blade, we can use: <br />
```{{ $myVariable or "This variable was not set" }}```
