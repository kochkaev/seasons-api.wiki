`ru.kochkaev.api.seasons.object.SeasonObject` <br>
`ru.kochkaev.api.seasons.service.Season`

# Create season

A season is created in the same way as a config file, only this time you need to extend the SeasonObject class and refer to Seasons:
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