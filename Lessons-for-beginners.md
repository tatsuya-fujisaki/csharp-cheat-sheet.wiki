### How to switch between production and non-production environments
* **Recommended** ... Satisfying a specific condition leads to the production environment.
* **Not recommended** ... Failing to satisfy a specific condition leads to the production environment.

**Recommended**
```csharp
/* pseudo code */

GetEnvironment()
{
  if(specific-condition)
  {
    return production;
  }
  else
  {
    return non-production;
  }
}
```

**Not recommended**
```csharp
/* pseudo code */

GetEnvironment()
{
  if(specific-condition)
  {
    return non-production;
  }
  else
  {
    // For example,
    // if defining the word "DEV" somewhere is the condition to lead to a non-production environment,
    // defining "Development" or "UAT" or not defining any word leads to the production environment.
    return production;
  }
}
```