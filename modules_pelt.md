# Pelt

Pelt is an annoying yet popular module that will throw peanuts at your target. By default, only admins have the [authority](modules_authority) needed to use this command, but authority can be given to other users and roles.

# Pelt Commands
### pelt
```
pelt [@mention target1] [@mention target2]...
```

If you have the authority to do so, the mentioned targets will then get a peanut emoji reacted to every message they send in the server.<Br>
Nothing will change if the target was already pelted, or is a bot.

> Authority Required: `AllPelt`

### unpelt
```
unpelt [@mention target1] [@mention target2]...
```

If you have the authority to do so, the mentioned targets will stop receiving peanut emojis whenever they send any message in the server<br>
Nothing will change if the target wasn't pelted in the first place, or is a bot.

> Authority Required: `AllPelt`

### selfPelt
```
selfPelt
```

If you have the authority to do so, you can toggle your current pelt status.<Br>
It will pelt you if you weren't pelted, and vice versa.

> Authority Required: `AllPelt` **or** `SelfPelt`

# Authorities
To give and take authority, see the [authority module](modules_authority)

### AllPelt
If you have this authority, you are all powerful and can pelt anyone.

### SelfPelt
You can only pelt and unpelt yourself.