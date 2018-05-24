# How to decide between production and dev enviornments
* Recommended ... Meeting a special condition leads to production environment.
* Not recommended ... Meeting a special condition leads to dev environment.

**Recommended**
```csharp
/* pseudo code */

GetEnvironment()
{
  if(specific-condition)
  {
    // Special case
    return production;
  }
  else
  {
    // General cases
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
    // Special case
    return non-production;
  }
  else
  {
    // General cases
    return production;
  }
}
```