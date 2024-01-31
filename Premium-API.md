# Dependencies

#### Gradle

```
repositories {
    maven { url 'https://repo.jorisg.com/releases' }
}

dependencies {
    compileOnly 'com.gufli.kingdomcraft.premium:api:6.13.0'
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
    <groupId>com.gufli.kingdomcraft.premium</groupId>
    <artifactId>api</artifactId>
    <version>6.13.0</version>
    <scope>provided</scope>
</dependency>
```

# Javadocs

Read the [javadocs](https://jorisguffens.github.io/KingdomCraft/premium/) for full api coverage.

# Sample usage

```
KingdomCraftPremium kdcp = KingdomCraftPremiumProvider.get();

PowerApi powerApi = kdcp.powerApi();

// check if this module is enabled
if ( powerApi != null ) { 
    float power = powerApi.getPower(user);
}
```