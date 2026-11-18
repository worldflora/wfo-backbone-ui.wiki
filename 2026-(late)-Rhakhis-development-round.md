These are some notes on what has been fixed or changed in [this round of development](https://github.com/worldflora/wfo-backbone-ui/milestone/12). 

These changes were deployed 18th November 2026

## Updated core libraries

The front end uses three main technologies: __Bootstrap__ CSS for appearance, __React__ as a Javascript framework and __Apollo__ as a GraphQL client library. With this release we have updated React by two versions to 19+ and Apollo by one version to 4+. Bootstrap is already on 5+. This involved quite a lot work right across the code base as major version upgrades usually introduce breaking changes and new deprecation warnings. It is very worthwhile work however. Keeping the code base in line with the latest stable versions of the frameworks keeps it secure and avoids us going over a cliff edge when security or compatibility issues arise in old, unmaintained libraries.

## Homotypic names and basionym linking

The box that displays homotypic names is now sensitive to whether the ranks of the names are above or at and below species level. 

It was only possible to create basionym links to names below the level through the interface. This has been fixed so that names above species level can link to other names above species level and names at and below species level can link to each other as basionyms. Worth remembering (I had forgotten) that this linking mechanism is also sensitive to the __year__ field in each name. It won't let you set a name as a basionym of another name if the basionym has a higher value in the year field. If the name you want isn't appearing in the list then check the publication year fields. If either of the names have a blank year field then you can make the link but if you know the two names have this relationship you probably also know their years of publication and can enter this!

[Issue:168](https://github.com/worldflora/wfo-backbone-ui/issues/168)

## Improved checking on new name creation

When adding a new name to Rhakhis it runs checks to find homonyms. These are designed to prevent the creation of duplicates. The user has the confirm that they __really_ want to create another homonym. 

This checking has been tightened up as some duplicates above species level were getting through. Now accounts for known rank names and abbreviations included in the new name string, both when looking for duplicates and when setting the rank of the newly created name.

[Issue:148](https://github.com/worldflora/wfo-backbone-ui/issues/148)

## Polynomial names now render correctly

There was a bug in that names of __taxa__ with more than three name parts were rendering in the wrong order. 

For example:

`Rhododendron dilatatum var. ookuemontanum subsp. satsumense f. ookuemontanum Minamit` 

It now renders like this:

`Rhododendron dilatatum subsp. satsumense var. ookuemontanum f. ookuemontanum Minamit` 

This is obviously only for __taxa__ and based on the placement of __names__ which are made up of only three words under the code!

[Issue: 164](https://github.com/worldflora/wfo-backbone-ui/issues/164)

## Full synonymy modal dialogue now shows nomenclatural status

There was a request to show the nomenclatural status of names in the full synonymy popup. This has been added. Additionally, by popular request, these names are colour coded.

<img width="836" height="692" alt="image" src="https://github.com/user-attachments/assets/a6a51c07-a895-46c5-8d2e-1af079bd7cfb" />

[Issue: 173](https://github.com/worldflora/wfo-backbone-ui/issues/173)

## Activity tracker now does six month intervals

Reporting on user activity by six month interval coincides with the data release schedule.

[Issue: 174](https://github.com/worldflora/wfo-backbone-ui/issues/174)

## Curatorial team display added

Some TENs have created quite complex authorisation hierarchies. There is now a little green [ct] badge on the Editors box for taxa of the ranks: order, family, subfamily, tribe, genus and subgenus. Clicking on this badge will display a modal dialogue that lists all the taxa with curators assign at and below this taxon. This should make managing larger __curatorial teams__ a little easier.

<img width="874" height="731" alt="image" src="https://github.com/user-attachments/assets/262e1ac9-0d19-4e4f-ae1e-2b38a5b14e11" />

[Issue: 176](https://github.com/worldflora/wfo-backbone-ui/issues/176)

## Tooltips added to synonym badges

Clicking on the badges on the synonyms box enables the display of a full synonymy (heterotypic/homotypic) and bulk moving of the synonyms. These features were hidden but there are not tool tips on the badges to describe their functions.

## Bug in placement of quadrinomials fixed

There was a bug that prevented varieties (and other lower ranks) being added to subspecies (other than the autonym) through the interface. This has been fixed now. You can create Psychotria capensis subsp. riparia var. puberula (E.M.A.Petit) Verdc. if you want to!

## Buttons to move taxonomic references

When a new taxonomic treatment becomes a preferred taxonomic source the existing one needs to be moved to the "Other treatments" box. This was possible through a convoluted process of adding and removing references with the same URL. It has now been simplified with the addition of buttons on the edit modal dialogue.

<img width="832" height="529" alt="image" src="https://github.com/user-attachments/assets/ffb1cd48-50aa-4544-8ae4-58158f049c06" />
 

[Issue: 142](https://github.com/worldflora/wfo-backbone-ui/issues/142)

## Stats on placement changes

We track placement changes between each data release. These are now exported as a stats table that can be downloaded in the data section.


