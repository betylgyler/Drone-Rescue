# Drone-Rescue


## Introduktion

I det här projektet skulle jag skapa ett räddningsspel med en drönare i Unity. Tanken var att spelaren skulle styra en drönare, plocka upp olika lådor med hjälp av en magnet och transportera dem till en räddningszon.

Jag arbetade med projektet på egen hand. Jag försökte genomföra alla olika delar av uppgiften, men vissa saker var svårare än jag hade förväntat mig. Jag stötte också på flera problem som tog ganska mycket tid att lösa. Därför lyckades jag färdigställa några viktiga delar, men tyvärr inte hela spelet.

## Vad jag lyckades göra

### Drönarens rörelse

Jag skapade ett styrsystem för drönaren med hjälp av C#-skript och Rigidbody-fysik i Unity.

Drönaren kan flyga upp och ner, röra sig framåt och åt sidorna samt rotera. Jag lade också till en kamera som följer drönaren och gjorde så att propellrarna snurrar.

I början var drönaren väldigt svår att kontrollera. Den fortsatte att röra sig även efter att jag släppte knapparna. Jag ändrade därför skriptet och lade till dämpning för att få den att sakta ner mer naturligt. Det gjorde styrningen mycket bättre.

### Vatten och terräng

Jag skapade en terräng i Unity och lade till ett separat vattenobjekt.

Jag arbetade också med ett eget skript för vattenmesh som skapar vågor med hjälp av en sinusfunktion. Vågrörelserna animeras över tid.

Jag lyckades få vattensystemet att fungera, men jag hann inte förbättra utseendet så mycket som jag hade velat.

### Repsimulering

Jag skapade ett rep med hjälp av flera små sfärer som kopplades samman genom ett skript.

Tanken var att repet skulle bete sig som ett elastiskt rep med hjälp av fjäderkrafter och dämpning.

Jag lade också till en maximal kraftgräns så att repet kan gå sönder om det utsätts för för stor belastning.

Den här delen tog lite tid eftersom jag behövde se till att alla Rigidbody-objekt och repskriptet fungerade tillsammans.

### Magnet och lådor

Jag skapade tre olika lådor med olika vikter: 10 kg, 50 kg och 100 kg.

Jag skapade också ett magnetsystem till drönaren. Magneten kan aktiveras och stängas av med M-tangenten.

När drönaren kommer nära en låda drar magneten den till sig och kan fästa den vid drönaren. Jag testade detta i Unity och lyckades plocka upp en låda och få den att följa med drönaren.

Ett problem jag hade var att repet ibland gick sönder när jag försökte lyfta en låda. Jag behövde därför ändra kraftinställningarna för både repet och magneten innan systemet fungerade bättre.

### Game Manager

Jag skapade också ett Game Manager-skript som ska hantera delar av spelets logik.

Tanken är att det ska hålla koll på tiden, räkna hur många lådor som levererats, kontrollera om repet går sönder och visa information på skärmen.

Jag kopplade ihop de viktigaste objekten i scenen, men jag behöver fortfarande mer tid för att testa hela leveranssystemet ordentligt och kontrollera att allt fungerar som det ska.

## Problem jag stötte på

Jag hade en del problem under utvecklingen.

Ett problem var att drönaren var svår att styra. Den rörde sig för mycket och stannade inte ordentligt. Jag löste en del av detta genom att ändra rörelseskriptet och lägga till dämpning.

Jag hade också problem med Unitys input system. Kontrollerna fungerade inte i början eftersom projektet använde en annan inställning för inmatningssystemet än vad skriptet förväntade sig. Till slut löste jag det genom att ändra Active Input Handling till Both.

Ett annat problem var taggen Crate. Game Manager-skriptet letade efter objekt med taggen Crate, men jag hade inte skapat taggen i Unity. När jag väl skapade den och tilldelade den till lådorna försvann felet.

Magneten och repet orsakade också problem eftersom repet kunde gå sönder när jag försökte transportera en låda. Jag behövde testa olika kraftvärden för att få systemet att fungera bättre.

## Vad jag inte hann färdigställa

Tyvärr hann jag inte färdigställa alla delar av uppgiften.

Några saker som fortfarande behöver förbättras är:

- Göra vattnet och räddningszonen snyggare och tydligare.
- Ge lådorna olika färger och utseenden.
- Testa leveransräknaren och vinstskärmen ordentligt.
- Färdigställa och testa det egna virvelvindssystemet med partiklar.
- Göra drönarens styrning ännu smidigare.
- Testa alla olika lådvikter och repets kraftgränser.
- Förbättra spelets utseende överlag.

Jag fokuserade främst på att få de viktigaste funktionerna att fungera i stället för att lägga för mycket tid på utseendet.

## Testning

Jag testade projektet flera gånger direkt i Unity under arbetets gång.

Jag lyckades kontrollera att:

- Drönaren kan flyga och reagera på tangentbordets kontroller.
- Kameran följer drönaren.
- Propellrarna snurrar.
- Vattenvågorna animeras.
- Repet använder fjäderkrafter.
- Repet har en kraftgräns där det kan gå sönder.
- Magneten kan plocka upp och transportera en låda.
- Lådorna har olika massor inställda med Rigidbody.

Andra delar behöver fortfarande testas mer, särskilt hela räddningsuppdraget och virvelvindssystemet.

## Avslutande reflektion

Sammanfattningsvis var det här projektet ganska utmanande, särskilt eftersom jag arbetade ensam och behövde lära mig och lösa många problem under utvecklingens gång.

Jag har lärt mig mycket om Unity, C#-skript, fysik, Rigidbody-komponenter, krafter och hur olika system kan samarbeta i ett spel.

Jag är nöjd med att jag lyckades få flera viktiga delar att fungera, framför allt drönarens rörelser, repsimuleringen och magnetsystemet. Samtidigt vet jag att projektet inte är helt färdigt och att vissa krav fortfarande behöver förbättras.

Om jag hade haft mer tid skulle jag fokusera på att färdigställa de återstående funktionerna, förbättra utseendet och se till att hela spelet fungerar ordentligt från början till slut.

Även om jag inte hann färdigställa allt har jag lärt mig mycket under arbetets gång och fått en bättre förståelse för hur man skapar ett fysikbaserat spel i Unity.
