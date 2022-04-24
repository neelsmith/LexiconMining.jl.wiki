Welcome to the LexiconMining.jl wiki!



Maybe get 3rd-io principal parts with this:

`filter(m -> endswith(m.label, "io") && ! endswith(m.label,"tio") && ! contains(m.itype, "a_re") && ! contains(m.itype, "nis") && endswith(m.itype,"3"),mdata)`
