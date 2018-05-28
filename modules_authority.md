# The Authority Module

The authority module is basically a permission system. I named them authorities though so that they do not get confused with Discord's builtin permission system.

Authorities can be applied to specific users and roles. If a user leaves a server and returns, the authorities they had will automatically return [this is a bug and should be fixed in the future](https://github.com/crazycarl/CarlBot9000/issues/1).

Note that by default, users with server admin permission will by default be treated as though they have all authority. A few rare exceptions exist and those will be noted in the documentation for the modules where this exception is.

## Commands

### lsauth <ping target>

Lists authority. If no target user or role is pinged, it will give you a quick usage message and list all authority available for Carl Bot. If a target user or role is given, it will list all of the authorities they have.

### addauth [ping target] [authority name]

A target user or role must be provided here. This will give the target the authority named. The name must be exact, underscore, capitalization, and all. It's best you just copy/paste the authority name.

### rmauth [ping target] [authority name]

A target user or role must be provided here. This will remove the named authority from the target. The name must be exact, underscore, capitalization, and all. It's best you just copy/paste the authority name.


## Built in authorities

The authority module only has one builtin authority, and that is "manipulate_authority". This gives the target power to give and remove authorities.