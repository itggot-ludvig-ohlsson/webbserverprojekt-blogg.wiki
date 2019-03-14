# Utvecklingsdagbok
## 2019-02-07
### Vad jag har gjort
Jag har skapat en stub av en index sida med en enkel nav och titel, samt början till en databas. Jag har också förberett lite för registrering och inloggningen med några GET och POST request handlers.

### Vilka problem jag haft
Inte några än så länge förutom med CSS:n men det är inte direkt relaterat till den här kursen ändå.

### Vad jag ska göra nästa gång
Fixa registrering, inloggning, utloggning och planera mer vad mer som jag vill ha på bloggen och hur jag ska implementera det.

## 2019-02-21
### Vad jag har gjort
Jag har fixat registering, inloggning, utloggning, en basic layout och början till användarprofiler.

### Vilka problem jag haft
Bara några små buggar som felaktig indexing och stavfel som jag kunde fixa snabbt.

### Vad jag ska göra nästa gång
Fortsätta med användarprofilerna och fixa så att man kan skriva inlägg.

## 2019-02-28
Jag var sjuk.

## 2019-03-07
### Vad jag har gjort
Jag har lagt till "About me" till alla profilsidor (som går att ändra & spara). Jag lade också till en lista i sidebar:en av alla användare med länkar till deras profilsidor, och gjorde några små förbättringar.

### Vilka problem jag haft
Jag fick en hel del errors denna gången men jag fixade dem rätt så snabbt så jag kommer inte ihåg de flesta problemen. Jag kommer ihåg att jag råkade jämföra strings och integers en gång men det fixade jag med .to_i.

### Vad jag ska göra nästa gång
Fixa så att man kan skriva inlägg.

## 2019-03-14
### Vad jag har gjort
Jag har fixat så att man kan skriva & se inlägg och även så att man kan radera dem.

### Vilka problem jag haft
Små problem igen som jag inte kommer ihåg. Jag hade också problem denna gången med att försöka fixa en "before" som körs före alla routes p.g.a. att vissa variabler inte vara definierade där, men jag valde att skippa den för nu då det fungerar utan "before" ändå (men blir mindre kod med "before").

### Vad jag ska göra nästa gång
Vi har inga fler lektioner, men hemma ska jag göra så att man kan redigera inlägg också.