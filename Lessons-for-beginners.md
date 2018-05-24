# Best practices
* Make production environment special.
* Make non-production environments general.

**Recommended**
```csharp
// Pseudo code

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
// Pseudo code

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