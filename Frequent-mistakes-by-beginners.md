# Best practices
* Make the production environment special.
* Make dev environments general.

**Recommended**
```csharp
GetEnvironment()
{
  if(special-condition)
  {
    // The special case
    return production;
  }
  else
  {
    // General cases
    return dev;
  }
}
```

**Not recommended**
```csharp
GetEnvironment()
{
  if(special-case)
  {
    // The special case
    return dev;
  }
  else
  {
    // General cases
    return production;
  }
}
```