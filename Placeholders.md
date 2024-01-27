This library has its own placeholders feature,
allowing you to conveniently replace text blocks with data.

The pattern it uses is the following: %{placeholderId}_{args_if_supported}%

## Structure

The placeholders are divided into 2 types:
1) Registrable, i.e. global
2) Injectable, i.e. local

There is the [PlaceholderManager](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/placeholders/PlaceholderManager.java), which is used to save the global placeholders
and format the text.


## Registrable

The [Registrable placeholders](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/placeholders/RegistrablePlaceholder.java) are the ones which are
automatically used in every text which you try to format.

To register it you need to:

PlaceholderManager.registerPlaceholder(RegistrablePlaceholder object)

RegistrablePlaceholder is just an interface, so, you need to create an implementation for it,
or just use SimplePlaceholder and DynamicPlaceholder.
In most cases you will be fine with SimplePlaceholder, but if you need a placeholder to support arguments, then use DynamicPlaceholder

Example:

        new SimplePlaceholder(GTWModClient.instance,"player_level",
                ()-> String.valueOf(playerData.getLevel())
        ).register();

        new SimplePlaceholder(GTWModClient.instance,"player_rank",
                ()-> playerData.getRank()
        ).register();

        new SimplePlaceholder(GTWModClient.instance,"player_gang",
                ()-> playerData.getGang()
        ).register();
 
The second parameter is the pattern. I.e. %player_level%  %player_rank%  %player_gang%


## Injectable

It is the placeholder which is applied only if it is in a [PlaceholderContext](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/placeholders/context/PlaceholderContext.java).

The PlaceholderContext contains the [InjectablePlaceholderList](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/placeholders/InjectablePlaceholderList.java) objects.

InjectablePlaceholderList contains the [Injectable placeholders](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/placeholders/InjectablePlaceholder.java).

It is made this way, to be able to implement the InjectablePlaceholderList to the classes
which might be beneficial to support injectable placeholders.
The Config class and DisplayRenderer are such classes

PlaceholderContext can also merge different InjectablePlaceholderList objects,
it makes the injecting pretty simple.

Where is it used in a lib:

![image](https://github.com/Phoenix-Ra/AtumModCore/assets/53151806/c18350b0-4bfa-4df9-a657-c0728a068975)

![image](https://github.com/Phoenix-Ra/AtumModCore/assets/53151806/89ec4422-0714-4c3a-b54c-fb114290bc78)

![image](https://github.com/Phoenix-Ra/AtumModCore/assets/53151806/e52271d2-9610-4a40-ac17-43b8155628da)

And more







