### How to switch between production and non-production environments
* **Recommended** ... Satisfying a specific condition leads to the production environment.
* :skull: **Not recommended** ... Failing to satisfy a specific condition leads to the production environment.
  * For example, if defining the word "DEV" is the condition to lead to a non-production environment, defining "Development" or "UAT" or not defining any word leads to the production environment.

**Recommended**
```csharp
/* pseudo code */

GetEnvironment()
{
  if(specific-condition)
  {
    // Special
    return production;
  }
  else
  {
    // General
    return non-production;
  }
}
```

:skull: **Not recommended**
```csharp
/* pseudo code */

GetEnvironment()
{
  if(specific-condition)
  {
    // Special
    return non-production;
  }
  else
  {
    // General
    return production;
  }
}
```