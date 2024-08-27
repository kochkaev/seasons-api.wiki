`ru.kochkaev.api.seasons.service.Config` <br>
`ru.kochkaev.api.seasons.object.ConfigObject` <br>
`ru.kochkaev.api.seasons.object.TXTConfigObject`

# Configs and Langs

## Register Mod

First of all, when you start the server, you must register the configs. <br>

To register a config, you must call `Config.regModConfig(ConfigObject modConfig)` passing it an instance of the ConfigObject class as an argument. In turn, to create an instance you must call the constructor, passing it as arguments the ID of the mod, which you will use later to interact with configs, and default language.<br>
```java
Config.regModConfig(new ConfigObject("Your Mod ID", "en_US"));
```

To register the config files it is necessary to register the corresponding instances of TXTConfigObject class:<br>
```java
Config.getModConfig("Your Mod ID").registerConfigObject(instanceOfTXTConfigObject);
```
Or you can automatically register all instances of TXTConfigObject from some package.

Config files are saved in the path: <br>
`./config/Seasons/<Mod ID>/<filename>.txt`<br>
Or, if it is lang file:<br>
`./config/Seasons/<Mod ID>/lang/<filename>.txt`



## Create config files

To create config files, you need to create instances of the TXTConfigObject class.<br>
```java
// Create new class
public class YourConfig extends TXTConfigObject { ... } 
// Or create new anonymous class
TXTConfigObject yourConfig = new TXTConfigObject( ... ) { ... };
```

After creating an instance, you need to pass to the super class: mod ID you specified when registering configs, file name (if you create a language file, its name must match the language name) and file type (“config” or “lang”).
```java
// Create constructor in your class
public YourConfig() { super("Your Mod ID", "en_US", "lang"); }
// Or, if you creating anonymous class
TXTConfigObject yourConfig = new TXTConfigObject("Your Mod ID", "config", "config") { ... };
```

Your instance must implement method `public void generate() { ... }` to generate contents of the config file.
To generate contents you can use protected methods:
 * `addString(String str)` - adds the text written in String to the file.
 * `addСomment(String str)` - adds comment line to the file ("#" symbol insert automaticly).
 * `addVoid()` - adds void line to the file.
 * `addValue(String key, String value)` - adds to the file a line with a value that can be changed by the user in the file (in the format 'key: "value"').
 * `addValueAndCommentDefault(String key, String value)` - adds to the file a line with a value that can be changed by the user in the file and a comment with default value (in the format 'key: "value" # | default: "value"').

For Example:
```java
import ru.kochkaev.api.seasons.object.TXTConfigObject;
public class YourConfig extends TXTConfigObject {
    public YourConfig() {
        super("Your Mod ID", "config", "config");
    }
    @Override
    public void generate() {
        addString("# Example config file\n#\n");
        addVoid();
        addComment("Test value 1");
        addValue("value1", "example");
        addComment("Test value 2");
        addValueAndCommentDefault("value2", "0");
    }
}
```
```txt
# Example config file
#

# Test value 1
value1: "example"
# Test value 2
value2: "0" # | default: "0"
```



## Read data from configs
To get an instance of TXTConfigObject with data read from a config file<br>
```java
TXTConfigObject config = Config.getModConfig("Mod ID").getConfig("filename");
// Or, if you have one thing config file (returns first config file of all registered in that mod)
TXTConfigObject config = Config.getModConfig("Mod ID").getConfig();
```
To get an instance with data read from the lang file (an instance with data from the file for the currently installed language or default language is returned)<br>
```java
TXTConfigObject lang = Config.getModConfig("Mod ID").getLang();
```

To get data from an instance of TXTConfigObject, you can use:
* `getString(String key)` - to get String value.
* `getInt(String key)` - to get parsed to Integer value.
* `getLong(String key)` - to get parsed to Long value.
* `getFloat(String key)` - to get parsed to Float value.
* `getDouble(String key)` - to get parsed to Double value.
* `getBoolean(String key)` - to get parsed to Boolean value.


***


# Current state config

The current state config is a json config that stores data that changes during the game. <br>
It is saved at `./config/Seasons/current.json`

Read and write that is very simple!

### Read

You can use following method to get data from the current state config:
```java
String value = Config.getCurrent("key");
```

### Write
And you can use following method to write data to the current state config:
```java
Config.writeCurrent("key", "value");
```