### How to switch between production and non-production environments
* **Recommended** ... Satisfying a specific condition leads to the production environment.
* **Not recommended** ... Failing to satisfy a specific condition leads to the production environment.
  * e.g. If defining the word "DEV" somewhere is the special condition to lead to a non-production environment, defining "Development" or "UAT" or not even defining any word leads to the production environment. It will cause unintended production access.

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

**Not recommended**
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