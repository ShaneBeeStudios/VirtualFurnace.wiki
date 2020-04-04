You can quickly and easily add/shade in the VirtualFurnaceAPI to your plugin using Maven.

## Setting up maven repo
Currently VirtualFurnace is available via JitPack.io   
Example of adding jitpack to your repositories
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Example adding the api to your plugin's dependencies.
For the score, make sure to use `compile` to shade in the resource.
```xml
<dependencies>
    <dependency>
        <groupId>com.github.ShaneBeeStudios</groupId>
        <artifactId>VirtualFurnace</artifactId>
        <version>1.0.0-Beta1</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

You will also want to redirect the shade using Maven's shade plugin.   
Here is an example how to add the shade plugin to your POM
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-javadoc-plugin</artifactId>
            <version>3.1.1</version>
            <configuration>
                <links>
                    <link>https://hub.spigotmc.org/javadocs/spigot/</link>
                </links>
            </configuration>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.2.1</version>
            <executions>
                <execution>
                    <id>shade</id>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <relocations>
                    <relocation>
                        <pattern>com.shanebeestudios.vf.api</pattern>
                        <shadedPattern>com.myplugin.VirtualFurnaceAPI</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </plugin>
    </plugins>
</build>
```