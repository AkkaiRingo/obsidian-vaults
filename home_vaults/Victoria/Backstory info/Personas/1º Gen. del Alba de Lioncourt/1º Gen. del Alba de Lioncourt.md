
```dataview 
table aliases[0] as Número, Raza, Profesión, Lugar
from #Persona 
where startswith(file.folder, this.file.folder) and !regexmatch(file.name, this.file.name)
sort aliases[0] ASC
```

```dataview 
table embed(imagen) AS Imágen
from #Persona 
where startswith(file.folder, this.file.folder) and !regexmatch(file.name, this.file.name)
sort aliases[0] ASC
```
