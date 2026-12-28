# Packing simulator

A Java console program that packs parcels into containers and shows how well the space is used.

Each parcel goes into the container it fits best: the one with the least free space left, adjusted for
how close the heights are. If none fits, a new container is opened. The program compares volumes and
outer sizes. It does not work out exact positions inside a container.

## Run it

Needs Java 21.

```
cd projekt
./gradlew run --console=plain
```

Enter the number of parcels and their sizes in metres, up to 2 x 3 x 5.

| File in `projekt/app/src/main/java/org/example` | Job |
| --- | --- |
| `App.java` | Menu and input |
| `PackingSimulator.java` | Chooses containers and prints the results |
| `Container.java`, `Package.java` | Sizes, volume and checks |

**Built with:** Java, Gradle
