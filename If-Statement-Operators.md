# If Statement
has the following structure:
```hocon
{
  "steps": [
  {  
  "if": {  
    "condition": {  
      <"condition" or "operator">
      },
      "then": [{<"processor" or "statement">}, {<"processor" or "statement">}]
      "else": [{<"processor" or "statement">}, {<"processor" or "statement">}]         
    }
  }
}
  ]
}
```
* [Operators](https://github.com/logzio/sawmill/wiki/Operators)
    * [And](https://github.com/logzio/sawmill/wiki/And-Operator)
    * [Or](https://github.com/logzio/sawmill/wiki/Or-Operator)
    * [Not](https://github.com/logzio/sawmill/wiki/Not-Operator)
* [Conditions](https://github.com/logzio/sawmill/wiki/Conditions)
    * [in](https://github.com/logzio/sawmill/wiki/In-Condition)
    * [hasValue](https://github.com/logzio/sawmill/wiki/hasValue-Condition)
    * [matchRegex](https://github.com/logzio/sawmill/wiki/matchRegex-Condition)
    * [exists](https://github.com/logzio/sawmill/wiki/exists-Condition)
    * [fieldType](https://github.com/logzio/sawmill/wiki/fieldType-Condition)
    * [mathComparator](https://github.com/logzio/sawmill/wiki/mathComparator-Condition)
* [Examples](https://github.com/logzio/sawmill/wiki/Conditions-Examples)
