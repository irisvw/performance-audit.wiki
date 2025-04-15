Ik heb een audit uitgevoerd voor de website https://www.broodjeben.com/. De test is uitgevoerd in incognito modus zodat extensies de score niet beïnvloeden.

## Desktop
### Score
![image](https://github.com/user-attachments/assets/a2b023e3-1318-46aa-9f4c-1144a939c487)

### Diagnostics
![image](https://github.com/user-attachments/assets/9fbd7471-0467-47db-9281-e1ec9c52bfbe)

### Problemen
- **Avoid large layout shifts:** Probeer te voorkomen dat de layout van de pagina verandert wanneer er meer content ingeladen wordt.
- **Enable text compression:** Tekstbestanden, zoals scripts en stylesheets, kunnen gecompressed worden om het formaat van het bestand te verkleinen.
- **Reduce unused CSS:** Verwijder CSS die niet gebruikt wordt of laadt het pas wanneer het nodig is.
- **Preconnect to required origins:** Gebruik preconnect om eerder connecties te leggen naar third-party resources.
- **Properly size images:** Zorg ervoor dat het formaat van je afbeeldingen ongeveer overeenkomt met het formaat waarop ze op de pagina weergegeven worden.
- **Largest Contentful Paint Element:** Meet wanneer het grootste content element wordt gerenderd.
- **Eliminate render-blocking resources:** De pagina heeft een script tag in de head die geen defer of async attribuut heeft, of de pagina heeft een link naar een stylesheet die niet disabled is en geen media attribuut heeft die overeen komt met het apparaat van de gebruiker. Hierdoor kan de pagina niet direct gerenderd worden.
- **Serve images in next-gen formats:** Gebruik WebP of AVIF in plaats van PNG of JPEG. Deze hebben vaak betere compressie.
- **Minify JavaScript:** Haal witruimte en onnodige code uit JavaScript bestanden om deze bestanden kleiner te maken.
- **Reduce unused JavaScript:** Verwijder JavaScript die niet gebruikt wordt of laadt het pas wanneer het nodig is.

### Waarschuwingen
- **Image elements do not have explicit width and height:** Specificeer een hoogte en breedte op afbeeldingen om layout shifts te voorkomen. Dit verbetert de Cumulative Layout Shift score.
- **Serve static assets with an efficient cache policy:** Sla afbeeldingen op op het apparaat van de gebruiker zodat ze niet elke keer opnieuw geladen hoeven te worden.
- **Ensure text remains visible during webfont load:** Sommige browsers verbergen tekst terwijl het font wordt geladen. Gebruik font-display om dit te voorkomen.
- **Some third-party resources can be lazy loaded with a facade :** Vervang derde partij content met statische elementen die niet functioneel zijn. Laad deze vervolgens als ermee geinteract wordt.
- **Does not use passive listeners to improve scrolling performance:** Markeer touch en wheel event listeners als passive.
- **Defer offscreen images:** Stel het laden van afbeeldingen die (nog) niet zichtbaar zijn uit totdat alle kritieke content is geladen. 
- **Efficiently encode images:** Compress je JPGs.
- **Avoid serving legacy JavaScript to modern browsers:** Laad geen verouderde JavaScript code als dat niet nodig is.
- **Avoid enormous network payloads:** Zorg ervoor dat het laden van je pagina niet teveel data kost.
- **Minimize third-party usage:** Code van derde partijen zoals Facebook en Google kunnen je laadtijden verhogen.
- **Avoid long main-thread tasks:** 
- **User Timing marks and measures:** 
- **Avoid non-composited animations:** 
- **Avoid chaining critical requests**:

### Passed audits
- **Minify CSS:** Haal witruimte en onnodige code uit CSS bestanden om deze bestanden kleiner te maken.
- **Initial server response time was short:** 
- **Avoid multiple page redirects:** 
- **Use HTTP/2:** 
- **Use video formats for animated content:** Gebruik MPEG4 of WebM in plaats van gifs voor geanimeerde content.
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

## Mobile
### Score
![image](https://github.com/user-attachments/assets/506ca744-3b34-4597-9664-83c47ad49430)

### Verschillen
- Broodjeben scoort veel beter op desktop dan op mobiel. De first en de largest contentful paint duren respectievelijk 1 en 1.5 seconden, in plaats van 10 en 29.
- Op desktop lijkt layout shift een probleem te zijn - op mobiel juist weer helemaal niet.
- Ik merk dat ik telkens hele andere resultaten krijg. De score varieert van ongeveer 40 naar 60, en het is onduidelijk waar het verschil vandaan komt. De ene keer is layout shift wel een probleem, de andere keer niet. Dit maakt het lastig om onderzoek te verrichten.
- De diagnostiek lijkt bij desktop en mobiel vrijwel hetzelfde te zijn.


