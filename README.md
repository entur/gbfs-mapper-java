# gbfs-mapper-java

Bidirectional mapper between versions 2.x and 3.x of [GBFS](https://github.com/MobilityData/gbfs).

Usage:

```java
var target = GBFSMapper.INSTANCE.map(source, "en");
```

where `source` and `target` are instances of GBFS files from
[gbfs-java-model](https://github.com/entur/gbfs-java-model).

There is also a dedicated mapper for the feed name enums:

```java
assertEquals(GBFSFeed.Name.VEHICLE_STATUS, GBFSFeedNameMapper.INSTANCE.map(GBFSFeedName.FreeBikeStatus));
```

### Notes on language
Due to how internationalization works prior to version 3, this mapper only
supports mapping a single language. The language code must be given as the second argument
of the map method.

In case of mapping *to* version 3.x, the language argument will be used to populate all
language code fields. Conversely, when mapping *from* version 3.x, it will be used to lookup
the correct translation. Additional translations in the 3.x files will be lost.

For consistency, the language argument is required even for files that do not have any 
translations.

### Semantics of geofencing zones

[The semantics of the geometry was changed](https://github.com/MobilityData/gbfs/pull/481)
in version 3.x of `geofencing_zones.json`. It used to be the case that
"A clockwise arrangement of points defines the area enclosed by the polygon,
while a counterclockwise order defines the area outside the polygon".

However, polygons are mapped as is, without regards to changes in semantics.

## Releasing

[![Maven Central](https://img.shields.io/maven-central/v/org.entur.gbfs/gbfs-mapper-java)](https://central.sonatype.com/artifact/org.entur.gbfs/gbfs-mapper-java)

Pushes to `master` only build. To publish a release to Maven Central, open
[Actions > Release to Maven Central](https://github.com/entur/gbfs-mapper-java/actions/workflows/release.yml),
click **Run workflow** and choose the increment:

| From `1.2.3-SNAPSHOT` | Releases | Next version |
|---|---|---|
| `patch` (default) | 1.2.3 | 1.2.4-SNAPSHOT |
| `minor` | 1.3.0 | 1.3.1-SNAPSHOT |
| `major` | 2.0.0 | 2.0.1-SNAPSHOT |

The workflow commits both versions to `master` and tags the release. Do not change the version in `pom.xml` by hand.
