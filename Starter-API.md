# Dependencies

#### Gradle

```
repositories {
    maven { url 'https://repo.jorisg.com/releases' }
}

dependencies {
    compileOnly 'com.gufli.kingdomcraft.starter:api:6.13.0'
}
```

#### Maven

```
<repositories>
    <repository>
        <id>JorisG</id>
        <url>https://repo.jorisg.com/releases</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.gufli.kingdomcraft.starter</groupId>
    <artifactId>api</artifactId>
    <version>6.13.0</version>
    <scope>provided</scope>
</dependency>
```

# Javadocs

Read the [javadocs](https://jorisguffens.github.io/KingdomCraft/starter/) for full api coverage.

# Sample usage

#### Kingdoms & users

```
// Get the KingdomCraft instance
KingdomCraft kdc = KingdomCraftProvider.get();

// Get an online user by name or uuid
User onlineUser = kdc.getOnlineUser("iGufGuf");
System.out.printf("The kingdom of %s is %s%n", onlineUser.getName(), onlineUser.getKingdom().getName());

// Get an offline user by name or uuid
kdc.getUser("iGufGuf").thenAccept((user -> {
    System.out.printf("The rank of %s is %s%n", user.getName(), user.getRank().getName());
}));

// Get all kingdoms
kdc.getKingdoms().forEach(kingdom -> System.out.println(kingdom.getName()));

// Get kingdom by id
Kingdom kingdom = kdc.getKingdom(1);
System.out.printf("Amount of members in kingdom %s: %o%n", kingdom.getName(), kingdom.getMemberCount());

// Get kingdom by name
kingdom = kdc.getKingdom("gufnation");
System.out.printf("The defaultrank of kingdom %s is %s%n", kingdom.getName(), kingdom.getDefaultRank().getName());

// Create a kingdom
kdc.createKingdom("gufland").thenAccept((kingdom) -> {
    System.out.printf("Created kingdom: %s", kingdom.getName());
});

// Add a rank
Rank rank = kingdom.createRank("King");
System.out.printf("Amount of members in rank %s: %o%n", rank.getName(), rank.getMemberCount());

rank.setLevel(10);

// ALWAYS SAVE ASYNC
kdc.saveAsync(rank);

// Get relations of a kingdom
kdc.getRelations(kingdom).forEach(rel -> System.out.println(rel.getType()));
```

#### Events
```
kdc.getEventManager().addListener(PlayerLoadedEvent.class, (event) -> {
    System.out.printf("The data of %s has been loaded.%n", event.getPlayer().getName());
});

kdc.getEventManager().addListener(UserJoinKingdomEvent.class, (event) -> {
    User user = event.getUser();
    System.out.printf("%s joined kingdom %s%n", user.getName(), user.getKingdom().getName());
});

kdc.getEventManager().addListener(UserLeaveKingdomEvent.class, (event) -> {
    User user = event.getUser();
    System.out.printf("%s left kingdom %s%n", user.getName(), oldKingdom.getName());
});

kdc.getEventManager().addListener(UserRankChangeEvent.class, (event) -> {
    User user = event.getUser();
    System.out.printf("Rank of %s changed from %s to %s%n", 
            user.getName(), event.getPreviousRank().getName(), user.getRank().getName());
});

kdc.getEventManager().addListener(KingdomDeleteEvent.class, (event) -> {
    System.out.printf("Deleted kingdom %s%n", event.getKingdom().getName());
});

kdc.getEventManager().addListener(KingdomCreateEvent.class, (event) -> {
    System.out.printf("Created kingdom %s%n", event.getKingdom().getName());
});
```