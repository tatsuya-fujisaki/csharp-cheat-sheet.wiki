### How to switch between production and non-production environments
* **Recommended** ... Satisfying a specific condition leads to production environment.
* **Not recommended** ... Failing to satisfy a specific condition leads to production environment.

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

**Not recommended (topsy-turvy)**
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