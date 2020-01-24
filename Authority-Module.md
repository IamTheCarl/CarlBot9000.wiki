# The Authority Module

The authority module is basically a permission system. I named them authorities though so that they do not get confused with Discord's builtin permission system.

Authorities can be applied to specific users and roles.

Note that by default, users with server admin permission will by default be treated as though they have all authority. A few rare exceptions exist and those will be noted in the documentation for the modules where this exception is.

### **Module callsign: `Authority`**

## Commands

### `list <@ping user/role>`

Use to list all authorities.
If a role/user was pinged, it will list the authorities that they have.

<br>

### `set [@ping user/role] [authority_name] [authority_modes]`

**Required Authority: `ManipulateAuthority`**

> _Valid authority modes:_
> * give
> * deny
> * ignore

Set an authority on a mode for a certain user/role.

## Built in authorities

The authority module only has one builtin authority, and that is **ManipulateAuthority**. This gives the target power to give and remove authorities.