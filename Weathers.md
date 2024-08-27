`ru.kochkaev.api.seasons.object.WeatherObject` <br>
`ru.kochkaev.api.seasons.service.Weather`

# Create weather

## Create object

A weather is created in the same way as a season, only this time you need to extend the WeatherObject class:
```java
// Create new class
public class YourWeather extends WeatherObject{ ... } 
// Or create new anonymous class
WeatherObject yourWeather = new WeatherObject( ... ) { ... };
```

After creating an instance, you need to pass to the super class: weather ID, which you will use in the future to receive this weather, weather display name (is set by a lambda expression for dynamic change if necessary, for example, when changing the language), raining and thundering of a weather (can be null if it should inherit from the previous weather; be careful, Minecraft may crashes if that values in this and previous weather is equals null), chance of set this weather (0 if this weather must not be set automatically), list of all seasons in which this weather is available, and is this weather nightly (true or false, can be null if this weather must not be set automatically).
```java
// Create constructor in your class
public YourWeather() { 
    super("yourWeatherID", 
            () -> Config.getModConfig("Your Mod ID").getLang().getString("keyOfYourWeatherDisplayName"), 
            false, false, 10, 
            Arrays.asList(Season.getSeasonByID("yourSeason"), Season.getSeasonByID("example")), 
            false); 
}
// Or, if you creating anonymous class
WeatherObject yourWeather = new WeatherObject("yourWeatherID", 
        () -> "Or static display name (not recommended)", 
        null, null, 0, 
        Collections.singletonList(Season.getSeasonByID("yourSeason")), 
        null) 
{ ... };
```

To register your weathers you can use method in Weather service:
```java
Weather.register(yourWeather);
```
Or you can automatically register all instances of WeatherObject from some package.



## Create content

Your instance must implement some methods: 
- `public void onWeatherSet() { ... }` - is called when a weather is set.
- `public void onWeatherRemove() { ... }` - is called when a weather is removed (setting another weather).

Optionally, you can implement `public void onReload() { ... }` with `@Override` annotation (calls when configs reload)

To create your weather content, you can use some protected methods inherited from WeatherObject:
- `sendMessage(String message)` - send a message to the server chat (to all online players) with default placeholders in the following format: "Seasons: Your message!".
- `sendMessage(String message, Map<String, String> placeholders)` - send a message to the server chat using custom placeholders (in placeholders from args, key is a replaceable sequence of chars from message, and value is a substitute for this sequence) in the following format: “Seasons: Your message!”. Also, you can use default placeholders.

For example:
```java
import ru.kochkaev.api.seasons.object.WeatherObject;
public class YourWeather extends WeatherObject {
    public YourWeather() {
        super("yourWeather", 
                () -> Config.getModConfig("Your Mod").getLang().getString("yourWeatherDisplayName"), 
                false, false, 10, 
                Arrays.asList(Season.getSeasonByID("yourSeason"), Season.getSeasonByID("example")), 
                true); 
    }
    @Override
    public void onWeatherSet() {
        sendMessage(Config.getModConfig("Your Mod").getLang().getString("yourWeatherSetMessage"));
    }
    @Override
    public void onWeatherRemove() {
    }
}
```
![image](https://github.com/user-attachments/assets/28e1f6e6-570a-4381-8302-891740b6b85a)


***


# Using weather

### Get weather info
You can use some methods to get any info about your weather:
- `getId()` - get ID of this weather.
- `getName()` - get the display name of this weather (result of lambda expression).
- `getChance()` - get chance of this weather set.
- `getRaining()` - get raining of this weather.
- `getThundering()` - get thundering of this weather.
- `getSeasons()` - get list of all seasons in which this weather is available.
- `isNightly()` - get this is nightly weather.
- `isEnabled()` - get the enabled state of this weather.

### Interact with weather
You can interact with weather, uses `setEnabled(Boolean enabled)` to toggle the enabled and disabled weather states (true or false). Disabled weathers will be not set automatically.


***


# Weather service

Weather service stores all weathers and makes it easy to interact with them.

### Get particular weather
To get the object of a particular weather you can use this method:<br>
```java
WeatherObject yourWeather = Weather.getWeatherByID("yourWeatherID");
```

### Get list of all registered weathers
To get the list of all registered weathers you can use following method:<br>
```java
List<WeatherObject> allWeathers = Weather.getAll();
```

### Get list of daytime weathers
To get the list of all available daytime weathers in particular season, you can use this method:<br>
```java
List<WeatherObject> daytimeWeathers = Weather.getSeasonDailyWeathers(instanceOfSeasonYouNeeded);
```

### Get list of night weathers
To get the list of all available night weathers in particular season, you can use this method:<br>
```java
List<WeatherObject> nightWeathers = Weather.getSeasonNightlyWeathers(instanceOfSeasonYouNeeded);
```

### Get chanced weather
To get the object of a chanced weather of some weather list you can use following method:<br>
```java
WeatherObject chancedWeather = Weather.getChancedWeather(listOfSomeWeathers);
```

### Get currently set weather
To get the object of the currently set weather you can use this method:<br>
```java
WeatherObject currentWeather = Weather.getCurrent();
```

### Get previous weather
To get the object of the previous weather you can use this method:<br>
```java
WeatherObject previousWeather = Weather.getPreviousCurrent();
```

### Is currently set weather nightly
To get nightly parameter of the currently set weather you can use following method:<br>
```java
Boolean isNight = Weather.isNight();
```

### Set chanced daytime weather
To set the chanced daytime weather in current season you can use following method:<br>
```java
Weather.setDay();
```

### Set chanced night weather
To set the chanced night weather in current season you can use following method:<br>
```java
Weather.setNight();
```

### Set weather
Finally, to set the particular weather you can use following method:<br>
```java
Weather.setWeather(instanceOfSpecificWeather);
```