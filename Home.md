Welcome to the r-tweaks wiki!

Rename a df variable name:
`names(ps@sam_data)[names(ps@sam_data) == 'sample'] <- 'sam'`

Make column names unique in case of duplicity
`make.unique(colnames(df), sep = "_")`