`ru.kochkaev.api.seasons.object.SeasonObject` <br>
`ru.kochkaev.api.seasons.service.Season`

# Create season

## Create object

A season is created in the same way as a config file, only this time you need to extend the SeasonObject class and refer to Season:
```java
// Create new class
public class YourSeason extends SeasonObject{ ... } 
// Or create new anonymous class
SeasonObject yourSeason = new SeasonObject( ... ) { ... };
```

After creating an instance, you need to pass to the super class: season ID, which you will use in the future to receive the season, and season display name (is set by a lambda expression for dynamic change if necessary, for example, when changing the language).
```java
// Create constructor in your class
public YourSeason() { super("yourSeasonID", () -> Config.getModConfig("Your Mod ID").getLang().getString("keyOfYourSeasonDisplayName")); }
// Or, if you creating anonymous class
SeasonObject yourSeason = new SeasonObject("yourSeasonID", () -> "Or static display name (not recommended)") { ... };
```

To register your seasons you can use method in Season service:
```java
Season.register(yourSeason);
```
Or you can automatically register all instances of SeasonObject from some package.



## Create content

Your instance must implement some methods: 
- `public void onSeasonSet() { ... }` - is called when a season is set.
- `public void onSeasonRemove() { ... }` - is called when a season is removed (setting another season).

Optionally, you can implement `public void onReload() { ... }` with `@Override` annotation (calls when configs reload)

To create your season content, you can use some protected methods inherited from SeasonObject:
- `sendMessage(String message)` - send a message to the server chat (to all online players) with default placeholders in the following format: "Seasons: Your message!".
- `sendMessage(String message, Map<String, String> placeholders)` - send a message to the server chat using custom placeholders (in placeholders from args, key is a replaceable sequence of chars from message, and value is a substitute for this sequence) in the following format: “Seasons: Your message!”. Also, you can use default placeholders.

For example:
```java
import ru.kochkaev.api.seasons.object.SeasonObject;
public class YourSeason extends SeasonObject {
    public YourSeason() {
        super("yourSeason", () -> Config.getModConfig("Your Mod").getLang().getString("yourSeasonDisplayName"));
    }
    @Override
    public void onSeasonSet() {
        sendMessage(Config.getModConfig("Your Mod").getLang().getString("yourSeasonSetMessage"));
    }
    @Override
    public void onSeasonRemove() {
    }
}
```
![image](https://github.com/user-attachments/assets/ff62a1c5-6403-4a84-8d0a-4a4ecc5cd8e0)


***


# Using season

### Get season info
You can use some methods to get any info about your season:
- `getId()` - get the season ID.
- `getName()` - get the season display name (result of lambda expression).
- `isEnabled()` - get the season enabled state.

### Interact with season
You can interact with season, uses `setEnabled(Boolean enabled)` to toggle the enabled and disabled season states (true or false).


***


# Season service

Season service stores all seasons and makes it easy to interact with them.

### Get specific season
To get the object of a specific season you can use this method:<br>
```java
SeasonObject yourSeason = Season.getSeasonByID("yourSeasonID");
```

### Get list of all registered seasons
To get the list of all registered seasons you can use following method:<br>
```java
List<SeasonObject> allSeasons = Season.getAll();
```

### Get random season
To get the object of a random season of all registered seasons you can use following method:<br>
```java
SeasonObject randomSeason = Season.getRandomSeason();
```

### Get currently set season
To get the object of the currently set season you can use this method:<br>
```java
SeasonObject currentSeason = Season.getCurrent();
```

### Set season
Finally, to set a season you can use following method:<br>
```java
Season.setSeason(instanceOfSpecificSeason);
```