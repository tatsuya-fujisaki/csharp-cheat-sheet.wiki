# Best practices
* Make the production environment **special**.
* Make non-production environments **general**.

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
    // general cases
    return non-production;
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
    return non-production;
  }
  else
  {
    // General cases
    return production;
  }
}
```