# Principe 2 - Functies

## Houd functies klein
Een functies is (idealiter) niet meer dan ~10 regels 

**FOUT**
```
public static String getRenderedPageWithSetupsAndTeardowns(
    PageData pageData, boolean isSuite
) {
    boolean isTestPage = pageData.type === PageType.TEST;
    if (isTestPage) {
        if (isSuite) {
            PageData suiteSetup = PageCrawlerImpl.getInheritedPage(
                SuiteResponder.SUITE_SETUP_NAME
            )
            pageData.add(suiteSetup)
        }
        PagePath setup = PageCrawlerImpl
            .getInheritedPage("SetUp")
        pageData.addPath(setup)

        PagePath teardown = PageCrawlerImpl
            .getInheritedPage("TearDown")
        pageData.addPath(teardown)
    }
    pageData.constructFinalPage()
    String renderedPage = pageData.getHtml()

    return renderedPage;
}
```
**GOED**
```
	public static String getRenderedPageWithSetupsAndTeardowns(
    PageData pageData, boolean isSuite
) {
    if (isTestPage(pageData))
        includeSetupAndTeardownPages(pageData, isSuite);
    return renderPage(pageData);
}
```

## Functies doen één ding
Onderstaande functie roept aanvullende functies aan met allen een eigen (en duidelijke) functionaliteit. Zit er nog meer code in je methode die qua logica onttrokken kan worden naar een op zichzelf staand stuk code? Extraheer deze dan! Dit komt de (chronologische) leesbaarheid van je code ten goede.
```
public static String getRenderedPageWithSetupsAndTeardowns(
    PageData pageData, boolean isSuite
) {
    if (isTestPage(pageData))
        includeSetupAndTeardownPages(pageData, isSuite);
    return renderPage(pageData);
}
```

## Functies lezen als een verhaal
Bovenstaande code is in 3 stappen, op chronologische volgorde, te lezen en direct te begrijpen
1. `if (isTestPage(pageData))`
2. `> includeSetupAndTeardownPages(pageData, isSuite);`
3. `return renderPage(pageData);`
 
## Gebruik duidelijke namen
Terugblik op het voorgaande onderwerp; het is niet nodig de inhoud van je functies te lezen om precies te weten wat ik van de output kan verwachten
* `getRenderedPageWithSetupsAndTeardowns()`
* `isTestPage()`
* `includeSetupAndTeardownPages()`
* `renderPage()`

## Beperk aantal argumenten
* Maakt chronologisch lezen makkelijker
* Code is makkelijker testbaar (we hoeven geen 20 combinaties van input te testen)
### Vermijd 'output-arguments'
Dit maakt het heel onduidelijk of we de output als return-value of in onze argument kunnen verwachten. Daarnaast is het gevaarlijk dat onze lokale variabelen onverwacht gemuteerd kunnen worden.