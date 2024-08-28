`ru.kochkaev.api.seasons.object.ChallengeObject` <br>
`ru.kochkaev.api.seasons.service.Challenge` <br>
`ru.kochkaev.api.seasons.ChallengesTicker`

# Create challenge

## Create object

A challenge is created in the same way as a weather or season, only this time you need to extend the ChallengeObject class:
```java
// Create new class
public class YourChallenge extends ChallengeObject{ ... } 
// Or create new anonymous class
ChallengeObject yourChallenge = new ChallengeObject( ... ) { ... };
```

After creating an instance, you need to pass to the super class: challenge ID, which you will use in the future to receive this challenge, list of all weathers in which this challenge is available, and is this challenge available if previous weather is in list of all weathers in which this challenge is available.
```java
// Create constructor in your class
public YourChallenge() { 
    super("yourChallengeID", 
            Arrays.asList(Weather.getWeatherByID("yourWeather"), Weather.getWeatherByID("example")), 
            true); 
}
// Or, if you creating anonymous class
ChallengeObject yourChallenge = new ChallengeObject("yourChallengeID", 
        Collections.singletonList(Weather.getWeatherByID("yourWeather")), 
        false) 
{ ... };
```

To register your weathers you can use method in ChallengesTicker:
```java
Challenge.register(yourChallenge);
```
Or you can automatically register all instances of ChallengeObject from some package.



## Create content

Your instance must implement some methods: 
- `public void register() { ... }` - is called when a challenge is registered (once).
- `public int logic(ServerPlayerEntity player, int countOfInARowCalls, int ticksPerAction) { ... }` - is called when a tick for particular player, if this challenge is available.
- `public void onChallengeStart(ServerPlayerEntity player); { ... }` - is called when a challenge starts for particular player.
- `public void onChallengeEnd(ServerPlayerEntity player); { ... }` - is called when a challenge ends for particular player.

### Logic
Method `public void logic(ServerPlayerEntity player, int countOfInARowCalls, int ticksPerAction) { ... }` is more important of all. This method is called when a tick for particular player, if this challenge is available. Arguments are passed to the method: player is particular server player for which will be applied challenge logic, countOfInARowCalls is count of successfully applied challenge logic for this player in a row, and ticksPerAction is timeout ticks when damage etc. You must return an Integer - new value for countOfInARowCalls (you can return any convenient int for your logic; 0 by default).
```java
@Override
public int logic(ServerPlayerEntity player, int countOfInARowCalls, int ticksPerAction) {
    
}
```

To create your challenge logic, you can use some protected methods inherited from ChallengeObject:
- `sendMessage(ServerPlayerEntity player, String message)` - send a message to the particular player with default placeholders in the following format: "Seasons: Your message!".
- `sendMessage(ServerPlayerEntity player, String message, Map<String, String> placeholders)` - send a message to the particular player using custom placeholders (in placeholders from args, key is a replaceable sequence of chars from message, and value is a substitute for this sequence) in the following format: “Seasons: Your message!”. Also, you can use default placeholders.
- `damage(ServerPlayerEntity player, RegistryKey<DamageType> key)` - to do a 1.0f amount of damage to a player (you can pick key from `ru.kochkaev.api.seasons.WeatherDamageType`).
- `damage(ServerPlayerEntity player, float amount, RegistryKey<DamageType> key)` - to do a certain amount of damage to a player (you can pick key from `ru.kochkaev.api.seasons.WeatherDamageType`).
- `damageCold(ServerPlayerEntity player)` - to do a 1.0f amount of cold damage to a player.
- `damageHot(ServerPlayerEntity player)` - to do a 1.0f amount of hot damage to a player.
- `damageStorm(ServerPlayerEntity player)` - to do a 1.0f amount of storm damage to a player.
- `giveEffect(ServerPlayerEntity player, RegistryEntry<StatusEffect> effect, int duration, int amplifier, boolean hideParticles)` - gives a specific effect to a specific player at a specific duration and amplifier (you can pick effects from `net.minecraft.entity.effect.StatusEffects`).
- `giveEffect(ServerPlayerEntity player, RegistryEntry<StatusEffect> effect, int duration, int amplifier)` - gives a specific effect to a specific player at a specific duration and amplifier with particle concealment (you can pick effects from `net.minecraft.entity.effect.StatusEffects`).
- `giveEffect(ServerPlayerEntity player, RegistryEntry<StatusEffect> effect, int amplifier)` - gives a certain effect permanently to a certain player with 
 a certain amplifier and particle concealment (you can pick effects from `net.minecraft.entity.effect.StatusEffects`).
- `giveEffect(ServerPlayerEntity player, RegistryEntry<StatusEffect> effect)` - gives a certain effect permanently to a certain player with a first level of amplifier and particle concealment (you can pick effects from `net.minecraft.entity.effect.StatusEffects`).
- `removeEffect(ServerPlayerEntity player, RegistryEntry<StatusEffect> effect)` - to remove specific effect from player (you can pick effects from `net.minecraft.entity.effect.StatusEffects`).
- `spawnParticles(ServerPlayerEntity player, ParticleEffect particles, boolean falling, double offsetY, int count)` - spawn certain particles with certain count and Y offset (you can pick particles from `net.minecraft.particle.ParticleTypes`).

### Give frozen effect
Also you can give to a player frozen effect (blue hurts and snowflakes on the screen). That method uses Tasks for creating frozen. For use it you must be save returnable lambda expression (by `ru.kochkaev.api.seasons.util.functional.IFuncRet` functional interface) to be able remove this effect. For more flexibility I recommending to use Maps with player as key and Lambda as value.
```java
// Create Map globally for class (before methods)
private static final Map<ServerPlayerEntity, IFuncRet> tasks = new HashMap();
// Give frozen effect to player
tasks.put(player, giveFrozen(player));
// Remove frozen effect from player
removeFrozen(tasks.get(player));
tasks.remove(player);
```

### Tasks
Finally, you can use Tasks (`ru.kochkaev.api.seasons.service.Task`) for your challenge logic. Tasks are triggered by each Minecraft tick until you remove it. Task uses returnable lambda expressions (by `ru.kochkaev.api.seasons.util.functional.IFuncRet` functional interface) to create callable tasks that retain their state and can terminate themselves. Lambda expression gets as argument and returns list of arguments who saves state of task.
```java
// Create simple task
IFuncRet task = List<Object> list -> {
    int i = (int) list.getFirst();
    return Arrays.asList(i+1);
}
// This task will count ticks
// Add task
Task.addTask(task, Arrays.asList(0));
// Remove task
Task.removeTask(task);

// Create auto completion task
IFuncRet autoCompletionTask = List<Object> list -> {
    int i = (int) list.getFirst();
    IFuncRet l = (IFuncRet) list.get(1);
    if (i<10) return Arrays.asList(i+1, l);
    Task.removeTask(l);
    return new ArrayList<>();
}
// This task will end when the count of ticks is 10
// Add task
Task.addTask(autoCompletionTask, Arrays.asList(0, autoCompletionTask));
```


***


# Getting challenge info

You can use some methods to get any info about your challenge:
- `getId()` - get ID of this weather.
- `getWeathers()` - get list of all weathers in which this challenge is available.
- `isAllowed()` - checks challenge allowing in current weather.
- `isAllowed(WeatherObject weather)` - checks challenge allowing in specific weather.
- `isAllowedInTicker()` - checks challenge allowing in ChallengeTicker (returns of this method and `isAllowed()` may be differ if challenge for one-time was force allowed or disabled in ChallengesTicker).
- `isEnabled()` - checks enabled state of this challenge.

Also you can uses `setEnabled(Boolean enabled)` to toggle the enabled state of this challenge (true or false). Only enabled challenges can be start and do logic.


***


# Challenge service

Challenge service stores all weathers and makes it easy to interact with them.

### Get particular challenge
To get the object of a particular challenge you can use this method:<br>
```java
ChallengeObject yourChallenge = Challenge.getChallengeByID("yourChallengeID");
```

### Get list of all registered challenges
To get the list of all registered challenges you can use following method:<br>
```java
List<ChallengeObject> allChallenges = Challenge.getChallenges();
```

### Get list of all challenges available in the current weather
To get the list of all challenges available in the current weather you can use following method:<br>
```java
List<ChallengeObject> currencyAvailabledChallenges = Challenge.getChallengesInCurrentWeather();
```

### Update list of all challenges available in the current weather
To update the list of all challenges available in the current weather you can use following method:<br>
```java
Challenge.updateChallengesInCurrentWeather();
```


***


# Challenges Ticker

Challenges Ticker - class responsible for starting and ending Challenges, as well as running the logic of each Challenges for each player each Minecraft tick.

### Add player to ticker
To add a player to the list of online players you can use this method:<br>
```java
ChallengeTicker.addPlayer(instanceOfServerPlayerEntity);
```

### Remove player from ticker
To remove a player from the list of online players you can use this method:<br>
```java
ChallengeTicker.removePlayer(instanceOfServerPlayerEntity);
```

### Add challenge to ticker
To add a challenge to the list of currently ticking challenges if it available you can use following method:<br>
```java
ChallengeTicker.addChallenge(instanceOfChallenge);
```

### Force allow challenge
To force allow challenge to start and do logic you can use this method:<br>
```java
ChallengeTicker.forceAllowChallenge(instanceOfChallenge);
```

### Force disable challenge
To force run `onChallengeEnd()` and disable challenge to do logic you can use this method:<br>
```java
ChallengeTicker.forceDisableChallenge(instanceOfChallenge);
```

### Get all allows challenges
To get the list of currently ticking challenges you can use following method:<br>
```java
ChallengeTicker.getAllowedChallenges();
```

### Is certain challenge allowed in ticker
To get is a certain challenge is on the list of currently ticking challenges you can use following method:<br>
```java
ChallengeTicker.isChallengeAllowed(instanceOfChallenge);
```

### Is ticker works
To get is the ticker works you can use following method:<br>
```java
ChallengeTicker.isTicking();
```