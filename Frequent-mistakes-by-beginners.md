# Best practices
* Make the production environment **special**.
* Make non-production environments **general**.

**Recommended**
```csharp
GetEnvironment()
{
  if(special_condition)
  {
    // Special case
    return production;
  }
  else
  {
    // General cases
    return nonProduction;
  }
}
```

**Not recommended**
```csharp
GetEnvironment()
{
  if(specialCase)
  {
    // Special case
    return nonProduction;
  }
  else
  {
    // General cases
    return production;
  }
}
```