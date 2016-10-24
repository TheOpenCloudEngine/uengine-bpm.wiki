# Activity Definition Information

## 어떤 액티비티가 SubProcess 내인지 아닌지
```
 boolean inSubProcess = (getParentActivity() instanceof SubProcess);
```

# Instance Information

## Multiple Instance 관련 토큰 ID 
```
 String scopeId = instance.getExecutionScopeContext().getExecutionScope()
 
```