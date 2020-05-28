# Rapport, post-mortem
Rapporten för det här arbetet ska vara i en post-mortem form. Fokus ligger på att identifiera dina erfarenheter av arbetet, de kan vara positiva eller negativa men du ska analysera hur du arbetar med dessa så att de kan undvikas eller upprepas. Du behöver alltså skriva mer än att X gick bra och Y gick dåligt. Rapporten ska innehålla följande delar.

## Bounce-a-Ball
## Inledning
Syftet med det här arbetet var att skapa ett grafik-baserat spel i Java. Målet för mig var att lära mig hur man kan använda grafik i Java för att visa det man vill på skärmen samt att skapa ett spel med naturtrogen fysik och kollisioner. Inspirationen till spelet jag valde att skapa kom från spelet _Breakout_ där spelaren studsar en boll på en paddel för att slå sönder block i luften. Jag valde att göra detta lite annorlunda och skapade istället ett spel där spelaren studsar en boll på en paddel men målet är endast att behålla bollen i rörelse och inte låta den missa paddeln. För att göra detta läste jag igenom koden jag fått som mall av min handledare för att förstå den och när jag gjort detta lade jag upp en planering för de olika delarna som skulle krävas i mitt spel. Sedan jobbade jag utifrån denna planering genom att skriva och ändra kod för att verkställa mitt projekt.
## Bakgrund
* Jag använde mig mycket av objektorienterad programmering i Java när jag skapade mitt spel. Det gjorde jag för att det gör det lättare att hålla reda på vad som är vad i koden och gör den mer lättläst. Då varje objekt innehåller de variabler som behövs för att kontrollera och använda det objektet är det lätt att välja vad man vill ändra för varje objekt och när. Istället för att ha en variabel `ballY` och en `ballX` har jag istället ett objekt `Ball` som innehåller en x- och y-koordinat för varje boll. På detta sätt är det lättare att se vilken kod som hör till vilken spelkomponent och det blir i framtiden mycket enkelt att skapa fler bollar då allt man i så fall måste göra är att skapa en ny instans av klassen `Ball` istället för alla variabler som krävs för att ha en fungerande boll. Då undviker vi upprepning av kod och koden blir mer lättläst.

    För att faktiskt rita ut spelet skapar programmet en bild av typen `BufferedImage`. Från denna hämtar programmet sedan en array med värden för varje pixel i bilden. Allt detta läggs sedan till i en `JFrame` som visar bilden för användaren med hjälp av en `BufferStrategy` och en instans av `java.awt.Graphics`. För att rita ut det användaren ska se sätter programmet olika värden för de olika pixlarna i bilden. Klassen `Graphics` rensar först skärmen genom att sätta alla pixlars värde till en färg och sedan får instanser av `Ball` och `Paddle` rita ut sig själva genom att ändra färgvärden i bilden på samma position som de befinner sig på.

* Berätta om ditt planeringsarbete.
* Redovisa din planering och dess delar.
## Positiva erfarenheter
Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.
## Negativa erfarenheter
Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.
## Sammanfattning
* Här redovisar du dina slutsatser, erfarenheter och lärdomar. 
* Reflektera över din produkt och dess/dina utvecklingsmöjligheter.
* Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet.