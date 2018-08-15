# Boilerplates
Each PP has some amount of standardized text.
The PP mechanism was developed to reduce the size and complexity of PP input documents while also minimizing some simple errors.

# Use
Including Boilerplates into a PP is simple, just include the attribute <code>boilerplate</code> with the value <code>yes</code> in the root <code>PP</code> element. 
For example:

```xml

<PP xmlns="https://niap-ccevs.org/cc/v1" name="General Purpose Operating System"
    boilerplate="yes">
  <PPReference>
```

If this attribute is set, the transform mechanism will insert the standardized text at the beginning of certain sections. 
