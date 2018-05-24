# Best practices
* Make production environment special.
* Make non-production environments general.

**Recommended**
```csharp
GetEnvironment()
{
  if(special-condition)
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
GetEnvironment()
{
  if(special-case)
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