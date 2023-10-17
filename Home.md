# Welcome to the ecosystemCondition wiki!


Here you can read more about how to orient on the GitHub repository.
See for example the wiki on indicator names and synonyms.

Here is a list of ecosystem condition indicator names that you can find in this repository.

![](https://github.com/NINAnor/ecosystemCondition/blob/main/images/wikiTable.png)



> Note: The table above is populated with `/data/indicatorNames.csv` and updated manually using `/R/update wiki table with indicator names.R`.

The indicator ID is created using the following structure:
- CO_FAMXXX_ET_VER

where
- CO = two letter country code (ISO 3166-1 alpha-2)
- FAMXXX = indicator family (a series of indicators calculated using the same data/method for different ETs). Three letters (FAM) and three numericals (XXX)
- ET = Ecosystem type. The following are distinguished: 
  + ur: urban ecosystems (incl. other artificial areas)
  + cr: croplands 
  + gr: grasslands (incl. natural, seminat) 
  + fo: forests 
  + he: heathlands (incl. seminat/nat, lowland/alpine/arctic...)
  + sv: sparsely vegetated ecosystems (incl. alpine/arctic types and glaciers)
  + iw: inland wetlands 
  + fw: freshwater (streams, rivers, lakes, reservoirs...)
  + tw: transitional waters
  + ma: marine ecosystems
  + al: alpine
  + ET: several, a combination of the above

- VER = version, three digits 