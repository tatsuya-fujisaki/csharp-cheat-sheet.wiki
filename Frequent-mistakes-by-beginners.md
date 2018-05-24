# Best practices
* Make the production environment **special**.
* Make non-production environments **general**.

**Recommended**
```csharp
/* preudo code */

GetEnvironment()
{
  if(special-condition)
  {
    /* special case */
    return production;
  }
  else
  {
    /* general case */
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
    /* special case */
    return non-production;
  }
  else
  {
    /* general case */
    return production;
  }
}
```