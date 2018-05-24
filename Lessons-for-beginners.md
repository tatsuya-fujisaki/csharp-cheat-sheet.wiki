# Best practices
* Make production environment special.
* Make non-production environments general.

**Recommended**
```csharp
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

**Not recommended (topsy-turvy)**
```csharp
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