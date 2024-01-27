Here you will find the information how to take advantage of using the AtumCore configuration api


As you have probably already noticed the library has its own Config class, with more methods to use

## Basics
How to create new config file?

AtumAPI.getInstance().createLoadableConfig()


![image](https://github.com/Phoenix-Ra/AtumModCore/assets/53151806/29d4d805-6d55-41f5-aab0-eae3b39bfb88)


It is automatically added to the ConfigManager of the AtumMod instance.


How to save&reload configs?

Use ConfigManager in AtumMod

![image](https://github.com/Phoenix-Ra/AtumModCore/assets/53151806/c30c37f2-8b59-4742-8304-28b28e6654fb)



Hey! Where the Config#getConfigurationSection method?!

No worries, it has been renamed to a more meaningful name - getSubsection()



## Advanced

