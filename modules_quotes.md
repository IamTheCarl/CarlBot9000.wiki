# Quotes
Remember the good old days of RoboNitori? Yeah, that was a really sad way for a bot to die... anyway, we've brought back a small bit of her with the quote module. It is designed to not only give you very similar behavior to Nitori's quote command, but can even import a Nitori quote list to your server.

## Quote Commands

Each of these commands is an extension of the quote command.

### $>quote [number]
Will print the quote that number is associated with.

### $>quote random
Will print a random quote.

### $>quote add "[your quote here]"
Adds your quote to the quote database. It will be assigned the number of the next open quote slot. If your quote is only one word you won't need the quotation marks around it, but if it has spaces or other white space within it you will need to put it in quote marks. I recommend you just always use the quote marks.

The person who creates this quote will be the only one who can edit or remove it, unless you have the `quote_admin` authority.

### $>quote remove [quote number]
Deletes a quote. The slot will still be owned by whoever the original owner is, but attempting to get the quote will just say "This quote was deleted.".

You can bring a quote back using the edit command.

### $>quote edit "[new quote]"
Enables you to change the quote or give a deleted quote text again.

### $>quote chown [quote number] [@mention new owner]
The owner of the quote or a quote_admin can change the owner of a quote.

### $>quote info [quote number]
Lists the quote text, the owner, channel of creation, and date of creation for a quote.

### $>quote setup
Sets up the quote database. The reason this is not done automatically is so that you have a chance to import quotes. Once setup has been done, you can not import quotes anymore unless you delete the quote database.

### $>quote delete_all
This command requires that you have the authority `infinity_gauntlet_of_quotes` to use. Discord admin permission will not override the requirement. This will delete the quote database and essentially undoes the setup. This will re-enable you to import quotes.

## Importing quotes from RoboNitori
If you have already setup the quote system, you must delete it before you can do this. Use the command `$>import_nitori` to import quotes from a NitoriQuote file. You must send the file as an attachment with the message containing this command.

# Authorities
## quote_admin
Users and roles with this authority can setup the quote system and edit/delete any quotes.

## quote_scrub
People will this authority are banned from using the quote commands.

## infinity_gauntlet_of_quotes
A one time use authority that works as a safety measure. It makes it so you have to take two steps to delete all quotes.