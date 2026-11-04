These are some notes on what has been fixed or changed in [this round of development](https://github.com/worldflora/wfo-backbone-ui/milestone/12).

## Updated core libraries

The front end uses three main technologies: __Bootstrap__ CSS for appearance, __React__ as a Javascript framework and __Apollo__ as a GraphQL client library. With this release we have updated React by two versions to 19+ and Apollo by one version to 4+. Bootstrap is already on 5+. This involved quite a lot work right across the code base as major version upgrades usually introduce breaking changes and new deprecation warnings. It is very worthwhile work however. Keeping the code base in line with the latest stable versions of the frameworks keeps it secure and avoids us going over a cliff edge when security or compatibility issues arise in old, unmaintained libraries.

## Homotypic names and basionym linking

The box that displays homotypic names is now sensitive to whether the ranks of the names are above or at and below species level. 

It was only possible to create basionym links to names below the level through the interface. This has been fixed so that names above species level can link to other names above species level and names at and below species level can link to each other as basionyms. Worth remembering (I had forgotten) that this linking mechanism is also sensitive to the __year__ field in each name. It won't let you set a name as a basionym of another name if the basionym has a higher value in the year field. If the name you want isn't appearing in the list then check the publication year fields. If either of the names have a blank year field then you can make the link but if you know the two names have this relationship you probably also know their years of publication and can enter this!

[Issue:168](https://github.com/worldflora/wfo-backbone-ui/issues/168)



 