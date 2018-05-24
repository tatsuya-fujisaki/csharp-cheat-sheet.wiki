# Best practices
* Make production environment special.
* Make non-production environments general.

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