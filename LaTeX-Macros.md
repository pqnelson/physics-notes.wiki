# Old Style Numbers for Paragraph Numbering
I have found old style numbers far more pleasing for paragraph numbering. So perhaps consider using:

```latex
\renewcommand\theM{\oldstylenums{\arabic{M}}}
```

I'll have to think of something similar for theorem numbering and so on, if I want *some* uniformity.