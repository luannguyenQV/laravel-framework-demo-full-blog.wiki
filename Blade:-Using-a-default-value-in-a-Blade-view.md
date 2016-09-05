In normal case, we can use:
```echo isset($Variable) ? $Variable : 'Default Message';``` 

But, in with blade, we can use:
```{{ $myVariable or "This variable was not set" }}```
