# Searching for lichens by state and county

These pages are intended to help people searching the Consortium of Lichen Herbaria (CLH) portal by state and county. There is one page for each state, listing the ways the state and its counties are written in the records. Each line can be searched with one click, or copied into the portal's State and County search boxes.

**These pages cover the 48 contiguous United States, and Hawaii.** They began there because those are the records the author knows best. The same method would work for Alaska, for the provinces of Canada, or for any other country.

## Why they are useful

A search finds the spelling(s) you give it. The Lichen portal holds about 1.7 million records from the United States, entered over many years, and the same place can be written in more than one way. A searcher has no means of knowing which spellings are there.

Two examples, both from the live portal on 2026-12-29:

| State box        | County box          | records found |
|------------------|---------------------|---------------|
| `Montana`        |                     | 35,059        |
| `Montana;Montna` |                     | 35,060        |
| `Washington`     | `Thurston`          | 1,465         |
| `Washington`     | `Thurston;Thureton` | 1,473         |

The one record that `Montna` adds is a holotype, of *Sarcogyne alcesensis*.

## How to use them

Open the page for your state and click **search** beside a county. The portal opens in a new tab with the results for every spelling in that line. To look for one species or genus, type its name in the box at the top of the page first.

To combine a place with other parts of the portal's search, such as collector or date, use **copy** instead, and paste the lines into the State and County boxes. The collection editor used by curators does not read these lines. A semicolon means "or". The State box needs the whole value to match. The County box needs only the beginning, so `Thurston` also finds "Thurston Co." and "Thurston County". Nothing else in a line is a code: the spellings are as they stand in the records. A question mark is part of what someone wrote, not a wildcard, so `Maine?` finds only records that say "Maine?".

The **search** buttons use neither the Classic Search nor the Advanced Search form. They go straight to the portal's results page. The lines from the **copy** buttons can be pasted into the State and County boxes of either form.

The search buttons rely on the form of the portal's web addresses as of 2026-12-30. If that changes, the copy buttons will still work.

## What the variants are, and are not

They say nothing about the people who typed them. They are what any system collects over many years if it accepts whatever is entered and does not check it afterward. They are listed here because a search finds *only* the spelling you give it.

Some are not mistakes at all. Chehalis County was the name of Grays Harbor County until 1915, and "Louisiane" is French.

## What they cannot do

-   Many records have nothing in the county field. Each page gives the number for its state. For those, the locality is the place to search.
-   A record that carries the name of a different, real county in the same state looks like any other, and cannot be found this way.
-   Matching a spelling to a county is an interpretation. Where no match was clear, the value is listed at the foot of the page.
-   The counts are from the public download of 2026-12-06. The portal can change daily.

## The table

`state_county_variants.tsv` holds the whole list, tab-delimited, free to use:

| column | meaning |
|------------------------------------|------------------------------------|
| state | the state meant |
| state_as_written | the state field, as the portal has it |
| county_as_written | the county field, as the portal has it |
| seems_to_mean | the county it was matched to; `?` if none, `(blank)` if the field is empty |
| records | number of records |

The same approach would work for other fields, such as country.

## Coverage

There are 49 states here. Alaska is left out for now, because its boroughs and census areas need a different treatment. Connecticut is shown with its eight counties, which are what the records use. Louisiana's parishes are in the County field. Virginia's independent cities have their own table.

The county names follow the federal FIPS list of counties, in a version from the 1990s, with later changes added by hand (Broomfield, Colorado; Miami-Dade, Florida; Oglala Lakota, South Dakota). Where a spelling was unclear, the match follows the author's own review of the records, and errors are possible.

These pages are part of [CLH_field_canvass](https://zoonomen-app.github.io/CLH_field_canvass/), which describes how each herbarium's records use the portal's fields.
