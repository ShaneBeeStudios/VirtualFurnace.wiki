You can quickly and easily add/shade in the VirtualFurnaceAPI to your plugin using Maven.

## Setting up maven repo
Currently VirtualFurnace is available on the [**ShaneBeeStudios Maven repo**](https://shanebeestudios.com/maven/com/shanebeestudios/)   
Example of adding ShaneBeeStudios to your repositories
```xml
<repositories>
    <repository>
        <id>shanebeestudios-repo</id>
        <url>https://shanebeestudios.com/maven/</url>
    </repository>
</repositories>
```

Example adding the api to your plugin's dependencies.
```xml
<dependencies>
    <dependency>
        <groupId>com.shanebeestudios</groupId>
        <artifactId>VirtualFurnace</artifactId>
        <!-- Obviously you will want to put the latest version here -->
        <version>1.0.0-Beta3.2</version>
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
                        <!-- Make sure to include the main package of VirtualFurnace -->
                        <pattern>com.shanebeestudios.vf</pattern>
                        <!-- This can be wherever you want it to be -->
                        <shadedPattern>com.myplugin.somepackage.virtualfurnace</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </plugin>
    </plugins>
</build>
```