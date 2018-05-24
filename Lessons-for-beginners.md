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
    return production;
  }
}
```