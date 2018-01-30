# Math [math]
* targetField
* expression

# Examples
```hocon
{  
  math: {  
    config: {  
      targetField: "message_slot.DispatchDurationMs"
      expression: "{{message_slot.DispatchDurationMs}} - {{message_slot.DequeueDurationMs}}"
    }
  }
}
```
```hocon
{  
  math: {  
    config: {  
      targetField: "SuccessRatio"
      expression: "{{number1}}/{{number2}}"
    }
  }
}
```