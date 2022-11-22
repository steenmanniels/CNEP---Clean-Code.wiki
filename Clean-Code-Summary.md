# Principe 1 - Naamgeving

## Geef intentie aan

**FOUT**
```
int d; // elapsed time in days
```

**GOED**
```
int elapsedTimeInDays;
int daysSinceCreation;
int daysSinceModification;
int fileAgeInDays;
```

**FOUT**
```
public List getThem() {
    List list1 = new ArrayList();
    for (int[] x : theList)
        if (x[0] == 4)
            list1.add(x);
    return list1;
}
```

**GOED**
```
public List getFlaggedCells() {
    List flaggedCells = new ArrayList();
    for (Cell cell : gameBoard)
        if (cell.isFlagged())
            flaggedCells.add(cell);
    return flaggedCells;
}
```

## Voorkom desinformatie

**FOUT**
```
class XYZControllerForEfficientHandlingOfStrings {
    // ...
}

class XYZControllerForEfficientStorageOfStrings {
    // ...
}
```

## Maak onderscheid
**FOUT**
```
getActiveAccount();
getActiveAccountData();
getActiveAccountInfo();
```

## Gebruik uitspreekbare namen
**FOUT**
```
private Date genymdhms;
private Date modymdhms;
```
**GOED**
```
private Date generationTimestamp;
private Date modificationTimestamp;
```

## Classes zijn zelfstandig naamwoorden
```
class Customer {}
class WikiPage {}
class AddressParser {}
```
### Voorkom 'noise-words'
```
class PersonInfo {}
class AccountData {}
```

## Methodes zijn werkwoorden
```
customer.setName("Mike")
string name = customer.getName()
if (customer.isOfAge()) {
    // ...
}
```

## Kies één term per concept
**FOUT**
```
customer.fetchName()
customer.getAge()
customer.retrieveOrders()
```
**GOED**
```
customer.getName()
customer.getAge()
customer.getOrders()
```