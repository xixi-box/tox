The generated TOML schema now accepts a ``replace`` table wherever a string value is expected, so a conditional
``runner`` such as ``{ replace = "if", ... }`` validates like the string it resolves to.
