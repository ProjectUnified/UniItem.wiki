## Add Dependency

You can check [this site](https://central.sonatype.com/artifact/io.github.projectunified/uni-item-all) for the lines to add the `uni-item-all` dependency for your built too

## Relocate

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <configuration>
        <relocations>
            <relocation>
                <pattern>io.github.projectunified.uniitem</pattern>
                <shadedPattern>YOUR_PACKAGE.uniitem</shadedPattern>
            </relocation>
        </relocations>
    </configuration>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

## Basic Usage

```java
AllItemProvider provider = new AllItemProvider();

ItemStack item = provider.item(new ItemKey("ia", "my_item")); // Get item from key, can be null
ItemKey key = provider.key(item); // Get key from item, can be null
```

More methods can be found [here](https://projectunified.github.io/UniItem/io/github/projectunified/uniitem/all/AllItemProvider.html)