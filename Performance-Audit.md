Ik heb een audit uitgevoerd voor de website https://www.broodjeben.com/.

## Lighthouse Test
De test is uitgevoerd in incognito modus zodat extensies de score niet beïnvloeden.

### Desktop
#### Score
![image](https://github.com/user-attachments/assets/0dd2fa9c-def2-49da-90c9-632b9fe8cb31)

#### Diagnostics
![image](https://github.com/user-attachments/assets/3010719f-688a-469d-ae51-b40b32048b76)

#### Problemen
- **Largest Contentful Paint Element:** Meet wanneer het grootste content element wordt gerenderd.
- **Eliminate render-blocking resources:** De pagina heeft een script tag in de head die geen defer of async attribuut heeft, of de pagina heeft een link naar een stylesheet die niet disabled is en geen media attribuut heeft die overeen komt met het apparaat van de gebruiker. Hierdoor kan de pagina niet direct gerenderd worden.
- **Enable text compression:** Tekstbestanden, zoals scripts en stylesheets, kunnen gecompressed worden om het formaat van het bestand te verkleinen.
- **Reduce unused CSS:** Verwijder CSS die niet gebruikt wordt of laadt het pas wanneer het nodig is.
- **Serve images in next-gen formats:** Gebruik WebP of AVIF in plaats van PNG of JPEG. Deze hebben vaak betere compressie.
- **Preconnect to required origins:** Gebruik preconnect om eerder connecties te leggen naar third-party resources.
- **Reduce unused JavaScript:** Verwijder JavaScript die niet gebruikt wordt of laadt het pas wanneer het nodig is.
- **Properly size images:** Zorg ervoor dat het formaat van je afbeeldingen ongeveer overeenkomt met het formaat waarop ze op de pagina weergegeven worden.
- **Minify JavaScript:** Haal witruimte en onnodige code uit JavaScript bestanden om deze bestanden kleiner te maken.

#### Waarschuwingen
- **Image elements do not have explicit width and height:** Specificeer een hoogte en breedte op afbeeldingen om layout shifts te voorkomen. Dit verbetert de Cumulative Layout Shift score.
- **Serve static assets with an efficient cache policy:** Sla afbeeldingen op op het apparaat van de gebruiker zodat ze niet elke keer opnieuw geladen hoeven te worden.
- **Ensure text remains visible during webfont load:** Sommige browsers verbergen
- **Some third-party resources can be lazy loaded with a facade :** 
- **Does not use passive listeners to improve scrolling performance:** 
- **Defer offscreen images :** 
- **Efficiently encode images:** 
- **Avoid serving legacy JavaScript to modern browsers:** 
- **Avoid enormous network payloads:** 
- **Minimize third-party usage:** 
- **Avoid long main-thread tasks:** 
- **User Timing marks and measures:** 
- **Avoid non-composited animations:** 
- **Avoid chaining critical req**:

#### Passed audits:
- **Minify CSS:** 
- **Initial server response time was short:** 
- **Avoid multiple page redirects:** 
- **Use HTTP/2:** 
- **Use video formats for animated content:** 
- **Remove duplicate modules in JavaScript bundles:** 
- **Preload Largest Contentful paint image:** 
- **Avoids an excessive DOM size:** 
- **JavaScript execution time:** 
- **Minimizes main-thread work:** 
- **Largest Contentful Paint image was not lazily loaded:** 
- **Avoid large layout shifts:** 
- **Avoids ``document.write()``:** 
- **Has a ``<meta name="viewport">`` tag with width or initial-scale:** 
- **Page didn't prevent back/forward cache restoration:** 
