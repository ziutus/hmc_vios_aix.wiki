# Review of lpar settings
## profile information
`lssyscfg -r prof #{frame}` - list information about profiles on frame
## Live data
`lshwres -r mem --level lpar -m #{frame}` - list information about memory assigned to each lpar (LIVE DATA)

`lshwres -r proc --level lpar -m #{frame}` - list information about processor settings for each lpar (LIVE DATA)

`lshwres -r virtualio --level lpar --rsubtype slot -m #{frame}` - list information about slots for each lpar (LIVE DATA)

`lshwres -r virtualio --level lpar --rsubtype serial -m #{frame}` - list information about serial slots for each lpear (LIVE DATA)

`lshwres -r virtualio --level lpar --rsubtype fc -m #{frame}` - list information about FC adapters (LIVE DATA)

`lshwres -r virtualio --level lpar --rsubtype eth -m #{frame}` - list information about eth adapters (LIVE DATA)

`lshwres -r virtualio --level lpar --rsubtype scsi -m #{frame}` - list information about scsi adapters (LIVE DATA)
