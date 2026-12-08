# AGENTS.md: werkgeheugen Cloudmarktplaats

Lees dit eerst. Wat hier staat is niet uit de code af te leiden.

## Wat dit is

Open-source marktplaats voor tweedehands IT- en homelab-hardware. AGPL-3.0,
publiek op github.com/cloudmarktplaats/cloudmarktplaats. Laravel 13 + Livewire 3
+ Postgres 16 + Redis, alles in Docker. Volledige beschrijving in `README.md`;
waarden in `docs/GOVERNANCE.md` en op /waarden.

De propositie is **architectuur boven beleid**: geen trackers, IP-retentie 24 uur
afgedwongen door een cronjob, EXIF gestript bij upload, geen cookiebanner omdat er
niets te vragen valt. Elke claim moet in code te controleren zijn, dat is niet
marketing maar de reden dat mensen meedoen. Bouw niets dat die belofte alleen op
papier waarmaakt.

## Deployen

**Deployen is een file-sync, geen `git pull`.** De git-repo op de server is oud en
misleidend; kijk er niet naar om te bepalen wat er draait.

```bash
tar czf - <gewijzigde bestanden> public/build \
| ssh node1 "pct exec 214 -- bash -lc 'cd /opt/cloudmarktplaats \
  && tar xzf - && chown -R 1000:1000 <paden> \
  && docker compose -f docker-compose.prod.yml exec -T -u www-data php-fpm php artisan migrate --force \
  && docker compose -f docker-compose.prod.yml exec -T -u www-data php-fpm php artisan config:cache \
  && docker compose -f docker-compose.prod.yml exec -T -u www-data php-fpm php artisan view:clear \
  && docker compose -f docker-compose.prod.yml restart php-fpm queue-worker'"
```

Aandachtspunten die een keer misgingen:

- **Routes worden gecachet op productie** (`bootstrap/cache/routes-v7.php`). Wijzig je
  `routes/web.php`, dan moet `route:cache` mee, anders krijgt de nieuwe route een 404.
- **Nieuwe Tailwind-classes vereisen `npm run build` en het meesturen van `public/build`.**
  Die map staat in `.gitignore` en wordt dus niet via git meegenomen.
- **Nginx hoefde vroeger als laatste herstart te worden**, omdat hij het IP van php-fpm
  eeuwig vasthield. Sinds 19-08 lost `resolver 127.0.0.11` in `docker/nginx/default.conf`
  dat op: php-fpm mag verhuizen zonder dat nginx eraan te pas komt. Verwijder die
  resolver niet, hij voorkomt een storing van minuten bij elke deploy.
- **`docker/nginx/default.conf` wijzigen? Dan `up -d --force-recreate nginx`, niet
  `nginx -s reload`.** Die bind-mount is een enkel *bestand*, en die hangt aan het
  inode. `tar xzf` vervangt het bestand door een nieuw inode, dus de container blijft
  aan het oude hangen: de reload slaagt, `nginx -t` zegt ok, en je draait nog steeds
  de vorige config. Op 21-08 bleef de redactie van claim-tokens daardoor uit terwijl
  alles groen leek, controleer altijd ín de container:
  `docker compose -f docker-compose.prod.yml exec -T nginx grep redacted /etc/nginx/conf.d/default.conf`.
- **Chown na een sync alleen de paden die je stuurde, en nooit `bootstrap/` als
  geheel.** `bootstrap/cache` is van uid 82 (www-data); zet je die op 1000, dan
  kan artisan zijn config- en routecache niet meer schrijven en faalt de deploy
  halverwege. Zelfde geldt voor `storage/`.
- **Sync en `route:cache` horen direct achter elkaar.** Tussen het uitpakken van
  een nieuwe view die naar een nieuwe route verwijst en het herbouwen van de
  routecache zit een venster waarin bezoekers een 500 krijgen. Op 19-08 waren dat
  er vier in twee seconden, zichtbaar geworden dankzij `platform:daily-check`.
- **`storage/` is van uid 82.** Artisan lokaal draaien buiten Docker faalt op de log;
  gebruik `docker compose exec -T php-fpm php artisan ...`.

### Wacht op de eerstvolgende deploy

Omdat deployen een file-sync is, zegt git níét wat er draait. Wat hier staat
is op `main` en nog niet op productie. Neem het mee met de volgende sync en
haal het dan uit deze lijst.

*(leeg op 01-09-2026, na vijf deploys op 1 dag. In volgorde: de
`autocomplete`-tokens op de auth-velden; de securityronde (negen bestanden, met
`route:cache` omdat `routes/web.php` wijzigde en `up -d --force-recreate nginx`
omdat de config een bind-mount van 1 bestand is); de herbouwde assetbundel; het
weghalen van axios; en de console-signatuur. Elke deploy met een eigen voor- en
nameting. `/c/a...b` ging van 500 naar 404, `/.well-known/security.txt` van 404
naar 200, X-Frame-Options en CSP staan er nu wél, X-Powered-By en het
nginx-versienummer zijn weg, en de JS ging van 21.971 naar 2.806 bytes gzip. In
de container geverifieerd dat de nieuwe nginx-config draait én dat de log nog
`/nieuwsbrief/[redacted]` schrijft met het geheim 0 keer erin.)*

**Op te ruimen als het rustig blijft:** op productie staan drie oude
JS-bundels en twee manifest-kopieën (`manifest.json.voor-2026-09-01`,
`manifest.json.voor-axios-verwijdering`). Dat zijn de rollbackpunten van
01-09. Weg als de week zonder klachten voorbij is.

Sinds de 13.31 → 13.32-upgrade van 22-09 staan er ook `composer.json.voor-1332`,
`composer.lock.voor-1332` en `vendor.voor-1332` (94 MB) op prod. Weg als 13.32
zonder klachten draait.

**CT 214 draait sinds eind november op node1 (NovoServe), niet meer op de R220.**
`ssh node1` en dan `pct exec 214`; het oude `root@192.168.178.88` bestaat niet meer.

**08-12-2026: composer audit van 54 naar 0.** Alleen de kwetsbare pakketten met
`composer update <pakketten> --with-dependencies` (Laravel 13.32 → 13.45,
Filament 3.3.61, Livewire 3.8.14, Symfony 7.4.2x); een kale `composer update`
had ook guzzle 7 → 8 meegenomen, en dat hoort bij een eigen ronde. Twee lessen:
in 13.45 is `argument()` getypeerd als array|bool|string|null, dus `(string)`
casten faalt in PHPStan (gebruik `is_string`); en **Filament-assets publiceren
zich niet vanzelf**: `filament:upgrade` in de post-autoload-dump faalt lokaal op
rechten en op productie draait composer met `--no-scripts`. Na een
Filament-update dus `php artisan filament:assets` als uid 1000 en
`public/js/filament` + `public/css/filament` meesturen. Rollbackpunt:
`*.voor-1345`. De oudere (`voor-13.31`, `voor-laravel13`, `voor-1332`) mogen weg.

**Tests met een vaste datum zijn tijdbommen.** `FetchNewsTest` had pubDate
22-09-2026 en viel op 21-11 om, zodra die ouder werd dan de 60-dagen-prune.
Gebruik `now()->sub...()` in fixtures die door datumlogica gaan.

Kwaliteitspoorten vóór elke deploy, alle drie groen:

```bash
docker compose exec -T php-fpm ./vendor/bin/pest
docker compose exec -T php-fpm ./vendor/bin/pint --test
docker compose exec -T php-fpm ./vendor/bin/phpstan analyse --memory-limit=512M
```

Faalt de EXIF-auto-oriëntatietest lokaal? Dan mist je php-fpm-image `ext-exif`:
`docker compose build php-fpm`. Productie heeft hem wel.

**Faalt er een hele reeks tests met `UnexpectedValueException: FilesystemIterator
... Permission denied`? Dan is dat niet de suite maar je eigen schijf.** In
`storage/framework/testing/disks` staan dan mappen van `root`, achtergelaten door
1 keer composer of artisan als root draaien. De testrunner is www-data en komt er
niet in. Repareren:

```bash
docker compose exec -T -u root php-fpm chown -R www-data:www-data /app/storage/framework/testing
```

Dit heeft tien dagen als "43 bestaande falers" in de projectnotities gestaan en
is op 11-09 opgelost. De suite was al die tijd heel: 835 tests, allemaal groen.
Draai `composer` lokaal dus **als uid 1000** (`docker compose exec -u 1000`),
nooit als root, anders zet je het meteen terug. `vendor/` is van 1000, `storage/`
en `bootstrap/cache` zijn van 82.

### Een framework-upgrade is geen gewone file-sync

De deploy hierboven raakt `vendor/` niet aan, en dat is bijna altijd goed. Maar
bij een wijziging in `composer.lock` moet je er zelf omheen bouwen. Zo ging de
Laravel 11 → 13-upgrade van 11-09:

1. `php artisan down --retry=60` **vóór** de sync. Bezoekers krijgen een 503 in
   plaats van stacktraces, en dat werkt ook terwijl de app niet kan booten.
2. Rollbackpunt zetten dat de database met rust laat:
   `cp composer.json{,.voor-laravel13} && cp composer.lock{,.voor-laravel13} && cp -a vendor{,.voor-laravel13}`
   (94 MB, en er is 18 GB vrij). Een PBS-restore van de hele container zou ook
   de database terugzetten en dus leden en advertenties kosten; dit niet.
3. Sync, dan `composer install --no-dev --optimize-autoloader --no-scripts` als
   **uid 1000**. `--no-scripts` is nodig omdat `package:discover` als uid 1000
   niet in `storage/logs` mag schrijven; draai die daarna los als www-data.
4. `migrate --force`, `config:cache`, `route:cache`, `view:clear`, herstart
   php-fpm, queue-worker **en scheduler** (die laatste draait de dagelijkse check
   en houdt anders de oude code vast).
5. `php artisan up`, en dan pas meten.

**De piped tar-stream hoort als éérste in het remote script, vóór elke `docker
compose exec`.** `tar czf - <files> | ssh ... "pct exec 214 -- bash -lc '...'"`
stuurt de tar over stdin. Zet je een `docker compose exec -T ...` (bijvoorbeeld
`artisan down`) vóór `tar xzf -`, dan tapt die exec stdin af en krijgt `tar` een
afgekapte stream (`gzip: stdin: unexpected end of file`). Op 22-09 stond prod
daardoor even in maintenance terwijl er niets gesynct was. Fix: `tar xzf -` als
eerste commando na `cd`, en `</dev/null` achter élke exec-call erna. Het
rollbackpunt (`cp` van composer.json/lock/vendor) mag ervóór, `cp` leest geen stdin.
Composer zit trouwens in de prod-container (`/usr/bin/composer`), dus je hoeft
geen 94 MB vendor over de lijn te sturen: sync alleen composer.json + composer.lock
en draai `composer install --no-dev` in de container.

`--no-dev` houdt Laravel Boost en de MCP-server van productie af. Dat hoort zo:
die staan in `require-dev` en horen daar te blijven.

**Larastan leest de Laravel-11-vorm `casts(): array` niet** en ziet een
`datetime`-cast dan als `string`. Los dat op het model op met een letterlijke
`@return array{...}`-shape boven `casts()`, zie `app/Models/Transaction.php`,
niet met een omweg op de aanroepplek.

## De nieuws-reader (22-09-2026)

`/nieuws` toont NL-tech feeds die de server zelf ophaalt en cachet; de browser
praat nooit met de bron, dus geen IP-lek en geen tracker. De 9 bronnen staan in
`FeedSourceSeeder` (live geverifieerd op 22-09; Techzine, Hardware.info en AG
Connect vielen af, zie de spec). `news:fetch` draait elke 20 min
(`cron('*/20 * * * *')` in `bootstrap/app.php`), elke bron in een eigen try/catch
met `last_error`, en snoeit items ouder dan 60 dagen. De reader leest alleen uit
de cache, dus een trage bron vertraagt de pagina nooit. Vlag: `news_reader`
(default aan). Spec + plan staan in `docs/superpowers/`.

De eerste deploy was geen gewone file-sync: 4 nieuwe tabellen (`migrate`), de
bronnen seeden (`php artisan db:seed --class=FeedSourceSeeder --force`, idempotent
op slug), `route:cache` omdat `routes/web.php` wijzigde, en `npm run build` +
`public/build` meesturen omdat er nieuwe Tailwind-classes bij kwamen (de chips,
`bg-cmp-blue/10`). Daarna 1x `news:fetch` zodat de pagina niet leeg opent.

**`everyTwentyMinutes()` bestaat niet in Laravel** (de frequenties springen van
15 naar 30). Zo'n verkeerde methode in de `withSchedule`-closure gooit pas een
`BadMethodCallException` als `schedule:list`/`schedule:run` draait, en dan valt
élke cronjob uit, ook de IP-retentie. De tests van de feature zelf vangen het
niet, want die roepen `schedule:list` niet aan; `TrafficLogRotationTest` wel.
Gebruik `cron('*/20 * * * *')`.

## Livewire kill-switches

Een feature-flag-controle in `mount()` is **geen kill-switch**: `mount()` draait
alleen bij de eerste page load, dus een pagina die al openstond klikt gewoon door
nadat de vlag om is. Dit gat is tijdens de koper-koppeling-reeks drie keer echt
aangetoond.

De plek is `boot()`. Livewire roept die aan bij mount én bij elke hydrate, telkens
vóór de actie, dus 1 regel dekt het hele component. Route-middleware helpt niet:
vervolgrequests gaan naar `/livewire/update`, niet naar de oorspronkelijke route.

**Maar alleen als het hele component van die feature is.** `Deals\Claim` en
`Profile\Deals` bestaan niet zonder de dealsfunctie, dus daar staat de check in
`boot()`. `Listings\Detail` is de publieke advertentiepagina die toevallig ook een
verkooppaneel heeft, zet je de check daar in `boot()`, dan 403't de hele pagina
zodra de vlag uit gaat. Daar hoort hij dus per muterende methode, zoals bij
`markSold()` en `newLink()`.

## Securityronde 01-09-2026

Een OWASP-ronde over de app, met actieve tests lokaal en alleen lezende
controles op productie. Zeven punten gerepareerd en gedeployd. Wat blijvend
geldt staat hieronder; de rest zit in de commits.

**Securityheaders staan op twéé plekken.** HSTS, Referrer-Policy en
X-Content-Type-Options komen uit de **Caddy op de VPS**, niet uit deze repo, en
daarom ontbreken ze lokaal. `docker/nginx/default.conf` vult aan met
X-Frame-Options, Permissions-Policy en CSP. Zet er nooit 1 bij die Caddy ook
stuurt: dubbele headers geven bij CSP de doorsnede van beide en breken dan stil.

**`www.` moet een 301 naar de apex blijven (Caddy op de VPS, sinds 10-11).**
Foto-URL's zijn absoluut op `APP_URL` (apex), en `img-src 'self'` blokkeert ze
op een pagina onder `www.`: alleen kapotte-afbeelding-icoontjes. Bart Juffermans
liep daar tegenaan toen www de site nog zelf serveerde.

**De CSP is geen XSS-verdediging en doet niet alsof.** `unsafe-inline` en
`unsafe-eval` staan erin omdat Livewire een inline configuratieblok neerzet en
Alpine zijn expressies met `new Function()` uitvoert. Zonder die twee werkt geen
knop meer, in de app noch in Filament. Wat de CSP wél afdwingt is
`frame-ancestors none`, `object-src none`, `base-uri self` en `form-action
self`. Komt er ooit een CDN of extern lettertype bij, dan moet het hier ook bij,
want alles is nu eigen origin.

**Wat goed bleek en zo moet blijven.** Alle 13 methodes die een ID van de client
aannemen controleren eigendom, via de policies of via een gescopete relatie, en
er is bewust geen `before()`-admin-bypass. De foto-upload doet
`getimagesizefromstring` op de echte bytes en **hercodeert via GD**, wat elke
ingebedde payload vernietigt; bestandsnamen komen van de server. Alle ruwe SQL
is geparameteriseerd: `'; DROP TABLE users; --` door de ltree-filter liet de
tabel intact.

**De CRLF-advisory (CVE-2026-48019) is reproduceerbaar maar niet uitbuitbaar.**
De regels `email` en `email:rfc` accepteren `"a\r\nBcc: x@y.nl"@b.nl`, maar
`Symfony\Component\Mime\Address` weigert hem alsnog. Er komt dus nooit een
geïnjecteerde header naar buiten, en dát is waarom de ignore-regel in
`composer audit` verdedigbaar is. Niet omdat de kwetsbaarheid niet bestaat.

**De JS-bundeldrift is in een eigen deploy rechtgezet** (01-09, na de
securityronde). Productie draaide `app-BbTNh9mu.js` met axios 1.19.0 terwijl de
lockfile 1.20.0 zegt: Dependabot bumpte het in git, maar `public/build` werd
nooit herbouwd en meegestuurd. Nu `app-CXZ0B1OJ.js`. Geen advisory, gewoon
onderhoud.

Twee dingen die dat opleverde en die je vaker kunt gebruiken. **De oude assets
blijven op productie staan** (een sync voegt toe, verwijdert niet), dus
terugdraaien is alleen `manifest.json` terugzetten; er staat een kopie als
`public/build/manifest.json.voor-2026-09-01`. En **vergelijk vóór het deployen
wat er écht verschilt**: het stuk vanaf `photoLightbox` tot het einde van de
bundel was byte-identiek in oud en nieuw (1482 tekens), dus alleen het
axios-blok veranderde en de lightbox kon niet breken. Daarna op productie
bevestigd door de lightbox echt te openen.

**Axios is er daarna uit gegaan, en dat scheelde meer dan gedacht.**
`bootstrap.js` was de standaardregel die Laravel bij een nieuw project
meelevert: `window.axios` zetten plus een `X-Requested-With`-header. Livewire
praat met fetch en in de hele repo stond geen enkele aanroep. De bundel ging van
57,30 kB naar **5,76 kB**, gzip van 22,09 naar **2,69 kB**; ik had het vooraf op
~3 kB gzip geschat en dat was ruim tien keer te laag.

De manier waarop dat is vastgesteld is herbruikbaar: op productie `window.axios`
vervangen door een getter die elke opvraging telt, en dan de site gebruiken.
Nul opvragingen op zowel de advertentielijst als de lightbox. Dat is harder
bewijs dan een grep, want het vangt ook aanroepen die niet in de bron staan.
`->ajax()`, `expectsJson()` en `X-Requested-With` komen in `app/`, `routes/`,
`config/` en `bootstrap/` nergens voor, dus die header miste niemand.
`tests/Feature/FrontendBundleTest.php` houdt de standaardregel er voortaan uit.

**De console draagt sinds 01-09 een signatuur.** "NICK ALDEWERELD" in
blokletters van twee rijen onder het cmp-logo, plus een regel naar
aldewereldconsultancy.nl. Twee dingen om te weten als je eraan komt. De kleur is
**merkoranje en bewust niet de inktkleur**: een devtools-console in donkere
modus staat op ongeveer `#202124` en daar is `#17191B` onzichtbaar op, terwijl
dit publiek juist devtools draait. En **beide blokletterrijen moeten exact even
lang blijven**; bewerk je er 1, dan staat de tweede verschoven en zie je dat
in een diff met het blote oog niet. `FrontendBundleTest` vergelijkt de lengtes.

**Buiten scope gebleven:** netwerk- en infrastructuurtesten op de VPS, Caddy,
Headscale en de Proxmox-host. Geen brute force, geen fuzzing, en niets dat data
op productie muteert.

## Wachtwoordmanagers en `wire:model` (01-09-2026)

Alle inlog-, registratie- en herstelvelden dragen sinds vandaag een
`autocomplete`-token, live sinds 01-09: `username` op elk veld dat het account
aanwijst, `current-password` en `new-password` op de wachtwoorden, `nickname` op
de weergavenaam (die is geen inlognaam), `off` op de uitnodigingscode. Bewaakt
door `tests/Feature/Auth/PasswordManagerSupportTest.php`.

Aanleiding was geen melding maar een LinkedIn-draadje waarin iemand voorstelde
plakken te blokkeren op wachtwoordvelden. Het antwoord daarop is nee, en het
naslaan van de eigen code leverde de omgekeerde fout op.

Drie dingen die je niet uit de code kunt aflezen.

**Het readonly e-mailveld op het herstelformulier is geen sierraad.** Chrome en
Firefox bieden het opslaan van een gewijzigd wachtwoord alleen aan als er in
hetzelfde formulier een veld met `autocomplete="username"` staat. Haal je het
weg, dan slaat de manager het nieuwe wachtwoord nergens op.

**`wire:model.blur` redt een autofill niet, ondanks wat de naam belooft.**
Livewire 3.8.6 luistert bij tekstvelden alleen naar `input`
(`dist/livewire.esm.js:3445`) en kent geen autofill-afhandeling. Zet een vuller
de waarde wél in de DOM maar vuurt hij geen event af, dan meldt het formulier
"E-mailadres is verplicht." terwijl het veld zichtbaar gevuld is. Gemeten in
Chrome op 01-09-2026, in beide richtingen. `.blur` lost dat niet op, want
`getModifierTail` (regel 11890) filtert `blur` eruit voordat het naar Alpine
gaat, en Livewires eigen `@blur` roept alleen `$commit()` aan: die verstuurt de
bestaande staat zonder de DOM te lezen. Geprobeerd, gemeten, weer verwijderd.
**Dit gat staat dus nog open** en is met een modifier niet te dichten. De
gangbare managers vuren `input` wel af, dus het bijt alleen bij een niet-gangbare
vuller. Kandidaat als het ooit gemeld wordt: `wire:model.fill`, want die
modifier komt wél door `getModifierTail` heen en leest de elementwaarde bij het
binden. Niet getest, dus niet geplaatst.

**Plakken blokkeren op wachtwoord- of MFA-velden: nooit doen.** NIST SP 800-63B
§5.1.1.2 schrijft voor dat verifiers het moeten toestaan. Er staat een test op
die het tegenhoudt als iemand het ooit goedbedoeld voorstelt.

## Veldlengtes en de 72-bytegrens van bcrypt (01-09-2026)

Aanleiding: Hans Kruse merkte op LinkedIn op dat aanmeld-, inlog- en
wachtwoordschermen bij grote partijen verschillende regels hanteren en dat het
verderop in de keten alsnog misgaat (zijn voorbeeld: KPN kapt een adres af op
52 tekens). Tegen de eigen code aangehouden, en dat leverde 1 echte fout op.

**Wat in orde bleek.** Gebruikersnaam is `max:30` in de validatie én
`VARCHAR(30)` in de kolom. Wachtwoord is `min:10` bij registreren én bij
herstellen. Een geldig adres van 250 tekens wordt opgeslagen, een van 300
geeft een veldfout en geen 500.

**Inloggen heeft bewust geen `min` op het wachtwoord, en dat moet zo blijven.**
Wie zich inschreef toen de grens lager lag moet gewoon kunnen inloggen. Zou
het inlogscherm de nieuwe grens afdwingen, dan sluit je bestaande leden buiten
zonder ze iets te kunnen aanbieden. `FieldLengthConsistencyTest` legt die
asymmetrie vast, inclusief de reden.

**Wat stuk was: bcrypt kijkt niet verder dan 72 bytes.** Aangetoond:

    Hash::check(72×"x" + "TWEE", bcrypt(72×"x" + "EEN")) === true

Twee verschillende wachtwoorden, hetzelfde account. Als aanval stelt dat weinig
voor (wie de eerste 72 bytes weet is binnen), maar een veld dat invoer stil
weggooit liegt tegen de gebruiker: wie een zin van 100 tekens kiest denkt dat
hij iets sterkers heeft. Opgelost met `App\Rules\PastesIntoBcrypt` op
registratie en wachtwoordherstel.

**Die regel telt bytes en geen tekens, en dat is het hele punt.** Laravels
`max:72` telt tekens; 40 keer "é" is 40 tekens maar 80 bytes. Met de
ingebouwde regel zou precies het geval waarvoor hij bestaat erdoor glippen.

Argon2id kent die grens niet en zou de nettere oplossing zijn, maar dat vraagt
om elke bestaande bcrypt-hash bij de volgende login om te zetten. Dat is een
migratie en geen validatieregel; niet half beginnen.

**Nog een les uit dezelfde ronde:** een lang e-mailadres is niet hetzelfde als
1 lange sliert. Het lokale deel mag 64 tekens maar elk DNS-label maximaal 63,
dus een domein van 189 tekens in 1 stuk is gewoon ongeldig. `email:strict`
weigerde dat terecht; mijn testdata was fout, niet de code. Staat als comment
bij de test zodat de volgende het niet "repareert".

## Wat de dagelijkse check van 02-09-2026 opleverde

Twee meldingen, twee echte fouten eronder. Allebei van hetzelfde soort: de
controle stond ergens waar hij niet langskwam.

**1. De ltree-guard zat alleen in `mount()`.** Dat is de helft van de deuren.
`mount()` draait bij de eerste paginalading; elke volgende Livewire-ronde
(sorteren, meer laden) gaat rechtstreeks naar `render()`. Het spoor in de log
wees dan ook naar `Browse.php(101)` en dat is `render()`. Nu staat de controle
in `guardPath()` en wordt hij vanuit allebei aangeroepen, en `$categoryPath`
heeft `#[Locked]`.

**Regel om te onthouden: een publieke Livewire-eigenschap die uit de route
komt hoort `#[Locked]` te zijn.** Zonder dat slot mag een vervolgverzoek hem
overschrijven, en dan is elke controle in `mount()` een formaliteit. Livewire
gooit met het slot `CannotUpdateLockedPropertyException` vóór `render()`; de
controle in `render()` blijft er als tweede slot op staan, want een slot dat
je alleen kent uit een attribuut is makkelijk weg te halen.

**2. De mail droeg de verkoper op iets te doen dat het scherm niet aanbood.**
"De verkoper kan een nieuwe sturen" klopte niet voor de enige rij die het
signaal afgaf: een verkoop van vóór de claim-link, met `claim_token` en
`claim_expires_at` allebei NULL. In `claim-link.blade.php` stond

    $expired = $transaction->claim_expires_at?->isPast() ?? false;

en op een NULL-datum geeft dat `false`. Die rij viel dus in de tak voor een
geldige link en de knop "Nieuwe link" bleef weg. Erger nog: `route()` met een
lege parameter gooit `UrlGenerationException`, en die regel stond bóven de
`@if`. De verkoper kreeg geen ontbrekende knop maar een 500 op zijn eigen
advertentiepagina.

**Regel om te onthouden: `?->` gevolgd door `?? false` maakt van "onbekend"
stilletjes "in orde".** Bij een vervaldatum is de veilige kant `?? true`.
Zoek dit patroon voordat je het opnieuw schrijft.

En breder: **een signaal in de dagelijkse mail dat een handeling voorschrijft,
hoort getoetst te worden aan het scherm dat die handeling moet aanbieden.**
Deze stond er twaalf dagen, elke dag opnieuw, en was niet uit te voeren.

## 1 deal is administratief bevestigd (03-09-2026)

Transactie 1 ("Jabra Speak spiderphone", verkoper rpaardekam, koper martijn,
gemeld 21-08) staat op `completed` omdat de **eigenaar** zei dat de koop is
doorgegaan, niet omdat de koper heeft geklikt.

**Dat verschil moet vindbaar blijven.** Het staat daarom in `admin_actions`
als `deal.confirmed_by_owner` (rij 44), met in `meta` de reden, wie het
bevestigde en dat het via de CLI ging. Wie ooit uitrekent hoeveel bevestigde
verkopen rpaardekam heeft, kan die ene eruit halen. Zonder die rij zou het
getal een bewijskracht suggereren die het niet heeft, en dat is precies wat
dit platform niet wil.

De aanleiding: de rij stamt van vóór de claim-link, dus token en vervaldatum
waren NULL en de koper had nooit een link gekregen. Een servicemail op 02-09
naar de koper bleef onbeantwoord.

**Regel voor een volgende keer:** een deal bevestigen namens iemand anders gaat
via `DealService::confirm()` en niet via een rauwe UPDATE, zodat de rij
dezelfde sloten en controles doorloopt, en er hoort altijd een
`admin_actions`-regel bij. Let op: `ip_hash` staat op NOT NULL, en vanaf de CLI
is er geen IP; `AdminActionLogger` valt in dat geval terug op een hash van
0.0.0.0. Zet dan `via: cli` in de meta, want die hash verraadt zelf niet waar
hij vandaan komt.

## Meten zonder analytics

Er zitten bewust geen trackers op, dus er is **geen funnel-data**. Elke vraag over
gedrag beantwoord je met SQL op productie, niet met een dashboard:

```bash
ssh node1 'pct exec 214 -- bash -lc "cd /opt/cloudmarktplaats \
  && docker compose -f docker-compose.prod.yml exec -T postgres psql -U app -d cloudmarktplaats -f /dev/stdin"' < query.sql
```

De vier metingen die er tot nu toe toe deden:

- `listings` per `state` + `count(DISTINCT user_id)`: hoeveel verkopers echt actief zijn
- `users.login_count`: terugkeer. Let op: de kolom bestaat pas sinds 26-07 met een
  backfill van 1, dus "1" is een ondergrens. De 0-groep is wél hard: `Register` roept
  `auth()->login()` aan zonder `recordLogin()`, dus 0 = nooit teruggekomen.
- `contact_relay_logs`: of er überhaupt contact gelegd wordt
- `transactions`: of dat contact ook wordt vastgelegd

Die laatste twee naast elkaar leggen was de vondst van 19-08: 14 contacten over 10
advertenties, 0 transacties. Niet omdat mensen niet handelden, maar omdat "Markeer
als verkocht" alleen op de publieke advertentiepagina stond en niet op Mijn
advertenties. **Als een getal op 0 staat, zoek eerst de knop voordat je de motivatie
van gebruikers in twijfel trekt.**

`deals_bevestigd` telde tot 21-08 `status = 'confirmed'`, een waarde die de enum
(`pending|completed|cancelled`) niet kent. Dat cijfer stond dus structureel op nul,
ongeacht wat gebruikers deden. Controleer bij een nulmeting altijd eerst of het
getal überhaupt kán bewegen.

## De dagelijkse check leest mee

`platform:daily-check` draait elke ochtend om 07:30 en mailt naar `OPS_DIGEST_TO`.
Hij telt **ook afwezigheid**: nul foto's of nul advertenties in een week is hier
een alarm, geen rustige week. Zo was de fotobug zes dagen onzichtbaar.

Het signaal voor deals die op bevestiging wachten alarmeert sinds 21-08 **niet**
meer op `silence_days` (7 dagen), maar op een verlopen claim-link
(`claim_expires_at`, geldig 30 dagen). Reden: een claim-link leeft vier keer zo
lang als `silence_days`, dus alarmeren op de oude regel liet elke normale, nog
niet geclaimde melding vanaf dag 7 dagelijks vals afgaan, in precies de mail die
dit platform als enige zichtbaarheid heeft. Legacy-rijen zonder `claim_token`
(van vóór de claim-link) hebben geen vervaldatum en vallen terug op de oude
`created_at`/`silence_days`-regel.

**Onbeantwoorde GitHub-issues komen sinds 31-08 ook langs.** Rob Turks melding
bleef 29 dagen liggen; meldingen op het platform komen sinds 22-08 in deze mail
terecht, issues nog niet, en dat was hetzelfde gat. `UnansweredIssues` haalt ze
ongeauthenticeerd op (de repo is publiek, 60 verzoeken per uur is ruim genoeg
voor 1 keer per dag). Drempel staat op 3 dagen, in `ops.issue_days`.

Dit is bewust **wel** een voorraadsignaal, in tegenstelling tot de regel
hieronder. Het mag hier omdat de knop bij ons ligt: antwoorden maakt het stil.
Bij `concepten_zonder_foto` lag die knop bij de verkoper, en daar ging het
daarom staan roepen. Eruit gefilterd: pull requests (het issues-endpoint geeft
die ook terug, anders alarmeert het elke week op Dependabot), issues die de
beheerder zelf opende, en issues waar hij al op gereageerd heeft. Onbereikbaar
GitHub geeft `null` en niet een lege lijst, zodat de mail "kon het niet
vaststellen" zegt in plaats van "alles in orde".

**Een voorraad is geen alarm.** `concepten_zonder_foto` telt álle concepten
zonder foto ouder dan 24 uur, en dat getal daalt alleen als de verkoper zelf
terugkomt, vijf van de tien zijn toetsenbordgeklets dat nooit afkomt. Het
alarmeerde daardoor elke ochtend op dezelfde tien rijen van juli en augustus,
terwijl de fotobug er al sinds 19-08 uit was en de tien verkopers op 22-08
gemaild waren. Erger dan ruis: een elfde geval zou "10 concept(en)" naar "11"
laten lopen en dat leest als dezelfde ochtend als gisteren. Sinds 24-08 telt het
**signaal** alleen concepten waarvan de eigenaar nog van niemand iets gehoord
heeft (`draft_reminded_at` én `photo_bug_notified_at` allebei leeg); het
**getal** blijft het volledige totaal, dus de voorraad blijft zichtbaar. Bouw je
een nieuw signaal, vraag dan eerst of het over aanwas of over voorraad gaat,
alarmeren op voorraad zonder afhandelmarkering gaat altijd vanzelf staan roepen.

Draai hem met `--show` om het rapport in de terminal te zien zonder te mailen.
Dat is ook de snelste manier om na een deploy te controleren of je niets hebt
gebroken, hij las binnen een dag vier 500's uit de log die niemand had gemeld.

---

## Geld en zichtbaarheid

1 regel, en die is niet onderhandelbaar: **geld mag identiteit kopen, nooit
positie.** Een bedrijf mag betalen voor een eigen pagina, zijn logo, zijn verhaal.
Betalen voor een hogere plek, langer meedraaien of voorrang in de feed breekt
"geen algoritmische manipulatie", punt 5 van de waarden, en dat is precies de
belofte waarvoor mensen hier zijn.

De grens van twee advertenties per verkoper op de voorpagina
(`RecentListings::$maxPerSeller`) is daar het technische anker van. Die staat er
bewust vóórdat er iemand betaalt. Haal hem niet weg zonder te beseffen wat je
daarmee opgeeft.

Of er überhaupt geld gevraagd wordt aan bedrijven, is op 20-08 in consultatie
gegaan, `GOVERNANCE.md` schrijft dat voor bij geldvragen. De teksten staan in
`launch/consultatie-bedrijven-en-geld.md`. **De terugkoppeling is verplicht:**
consultatie zonder gevolg is erger dan niets vragen, en dat staat in je eigen
governance.

---

## Geen moderatie vooraf meer (22-08-2026)

`features.moderation` staat **uit**. Een advertentie is meteen zichtbaar; de
wachtrij `pending_review` is een doorgeefluik van 1 regel in `Wizard::submit()`,
zodat de state machine de enige route naar `published` blijft en
`ListingPublished` netjes vuurt.

Aanleiding: Rob Turks advertentie stond dagen te wachten terwijl het product al
elders verkocht was. Bij het omzetten stonden er nog twee in de wachtrij, 1
sinds 30 juli, **23 dagen**. De wachtrij beschermde tegen rommel die we nog nooit
gezien hadden en kostte ondertussen echte verkopers.

**Wat blijft:** melden, afwijzen, offline halen, bannen. Alleen de poort vóóraf is
weg, niet het gereedschap erna. Een advertentie met een afwijzingsgeschiedenis
(`moderation_notes` gevuld) publiceert nooit vanzelf, dat oordeel van een mens
telt zwaarder dan de vlag.

**Terugdraaien is 1 configregel**, `FEATURE_MODERATION=true`, geen deploy. Dat is
met opzet: dit codepad is niet verwijderd. De teksten in de wizard, de FAQ en op
/wat-mag-erop volgen de vlag, dus ze blijven kloppen als je hem omzet.

**Het vangnet is `meldingen_open` in `platform:daily-check`**, en dat is nieuw. Er
werd nergens op meldingen gealarmeerd; ze stonden alleen in Filament, waar je voor
moet inloggen. Zonder poort vooraf is een gebruikersmelding het enige wat ons nog
waarschuwt, en de dagelijkse mail is de enige zichtbaarheid die dit platform heeft.
Alarmeert vanaf de eerste melding, niet vanaf een drempel, er wordt hier zo weinig
gemeld dat elke melding er een is om vandaag te bekijken. **Haal dat signaal nooit
weg zolang de moderatievlag uit staat**; dan is "we merken het vanzelf" een lege
bewering.

## Afhankelijkheden en `composer audit`

De CI-job `security` draait `composer audit` en `npm audit`, en die poort is
scherp: hij faalt op élk advies. Dat werkte ook, hij stond vanaf 6 augustus
rood op twaalf adviezen in guzzle en commonmark, maar niemand keek, ruim twee
weken lang. Sinds 22-08 openen Dependabot-PR's (`.github/dependabot.yml`) die
updates uit zichzelf, wekelijks en gegroepeerd; beveiligingsupdates komen los.

**Drie Laravel-adviezen stonden bewust genegeerd** in `config.audit.ignore` in
`composer.json`, mét reden per stuk, er bestond geen 11.x-fix. De ernstigste
was een CRLF-injectie in de standaard e-mailvalidatie (CVE-2026-48019, high),
pas opgelost vanaf Laravel **12.60**. Precies zoals hier destijds afgesproken
("verdwijnt de reden, dan horen de regels er in dezelfde PR uit"): de upgrade
naar Laravel 12 (03-09-2026) en door naar 13.12+ heeft alle drie gefixt, en de
ignore-regels zijn in diezelfde PR's verwijderd. `composer audit` faalt sindsdien
weer op elk advies, zonder uitzondering.

## Dependency-ronde en Arjan als vaste bijdrager (17-09-2026)

Vier PR's van arjankapteijn verwerkt, allemaal getest vóór merge en waar nodig
gedeployd. Arjan Kapteijn (PHP/Laravel-dev, eerste externe bijdrager sinds de
grote Laravel 13-PR #39) levert nu vaker via zijn fork; behandel zijn PR's als
serieuze bijdragen, niet als ruis.

- **#47 markdown in beschrijvingen**: `Str::markdown()` met `html_input: strip`
  en `allow_unsafe_links: false` in `Detail::descriptionHtml()`, vervangt het
  oude `nl2br(e())`. De CSP (`img-src 'self' data: blob:`) blokkeert bovendien
  remote tracking-pixels in een beschrijving, dus de "geen trackers"-belofte
  blijft dubbel afgedekt.
- **#51 soft-break-regressie**: CommonMark maakt van een enkele `\n` een soft
  break (witruimte), niet een `<br>`; verkopers schrijven 1 feit per regel zonder
  witregels, dus alles plakte aan elkaar. Gefixt met `renderer.soft_break =>
  "<br />\n"`. Arjan ving dit op zijn eigen advertentie. Getoetst met een `<br>`-test.
- **#45 composer-groep**: Laravel 13.30.1 -> **13.31.0** (+ livewire + dev-tools).
  `composer.lock` wijzigde, dus via het framework-upgrade-recept gedeployd
  (838 tests, pint, phpstan groen). Productie draait nu 13.31.0.
- **#44 autoprefixer** 10.5.4 -> 10.5.6 (build-time only) + **#49 MinIO**.

**MinIO Community Edition is dood.** MinIO Inc. haalde `minio/minio` op 11-09 van
Docker Hub. De dev/CI-stack wijst nu naar `quay.io/minio/minio` op een bevroren
tag (`RELEASE.2025-09-07T16-13-09Z`). Dit raakt alleen `docker-compose.yml`
(dev/CI), **niet** `docker-compose.prod.yml`; productie-opslag stond er los van.
De tag krijgt nooit meer een update, dus ooit naar een actief onderhouden
S3-alternatief (Garage of SeaweedFS).

**Rollbackpunten op productie op te ruimen als het rustig blijft:** naast
`vendor.voor-laravel13` + `composer.*.voor-laravel13` (van 11-09) staat er nu ook
`vendor.voor-13.31` + `composer.*.voor-13.31`. Beide sets weg zodra de week
zonder klachten voorbij is.

**Issue #50 open:** filterbaar categorie-overzicht om te bladeren (Arjans
suggestie). De ltree-categorieboom en `/c/{path}`-scoping liggen er al; het is
vooral UI. Meilisearch/Scout kan later los via `SearchInterface`, bewust buiten
scope van #50 gehouden.

## Beslissingen die vastliggen

- **Scope van wat er verkocht mag worden**: `docs/scope.md`, gepubliceerd op
  /wat-mag-erop, gelinkt vanuit de wizard en de FAQ. De categorieboom in
  `database/seeders/CategorySeeder.php` is de bron; die pagina is de leesbare versie.
  Wijzigen gaat via een openbaar issue, niet stilletjes.

  **Open sinds 31-08, in issue #36:** RAID/HBA-controllers hangen onder `storage`,
  maar de eerste verkoper die er een plaatste (een Dell PERC H200) zocht in de
  Servers-tak en week uit naar de bovenliggende categorie `servers`. Logisch vanuit
  wat de kaart aanstuurt, onlogisch vanuit waar hij zit. Drie mogelijke antwoorden
  met verschillende bijwerkingen: verplaatsen, op twee plekken laten staan, of de
  keuzelijst doorzoekbaar maken. **Nog niet gekozen**, en niet stilletjes kiezen:
  dit hoort in dat issue. Let op het bredere effect: verkeerd ingedeelde
  advertenties versnipperen het aanbod verder, en dichtheid is de bottleneck uit de
  OKR.
- **Zakelijke verkopers**: gebouwd op 20-08 (`seller_type` op `users`, instelling op
  `/profile/verkopen`, mededeling op de advertentie). Ontwerp in
  `docs/superpowers/specs/2026-08-19-zakelijke-verkoper-design.md`. Het label is een
  feitelijke mededeling, **geen keurmerk**, het KvK-nummer wordt niet geverifieerd,
  en afwezigheid van het label is evenmin een claim.

  **De ToS-tekst is geschreven op 31-08** en zit in artikel 6 van
  `tos.nl.md` / `tos.en.md`, gebundeld met de privacywijziging in versie `1.1.0`.
  Vastgelegd: de prijs die iemand invult is het bedrag dat de koper betaalt (btw dus
  inbegrepen, geen apart vinkje), en een zakelijke verkoper toont bedrijfsnaam en
  KvK maar geen adres, want de contact-relay blijft voor iedereen gelijk. Daarmee is
  de btw-weergave uit de lijst "nog open" af.

  **Waarom "wij verifiëren niet" mag, en tot wanneer.** De DSA legt platforms waar
  consumenten met handelaren contracten sluiten een verificatieplicht op voor
  handelaarsgegevens (artikel 30). Artikel 19 DSA stelt micro- en kleine
  ondernemingen daarvan vrij, en daar valt dit platform onder. Dat is dus geen gat
  dat we openlaten maar een positie die de wet vandaag toestaat. **Hij vervalt zodra
  het platform die drempel voorbij groeit**; dan wordt artikel 6 van de ToS onwaar en
  moet er echte verificatie onder. Niet juridisch getoetst; laat het nakijken vóór de
  MSP-werving.

  **Schuld met een naam: de aankondigingstermijn van 15 dagen.** Artikel 12 van de ToS
  belooft zakelijke verkopers dat een wijziging van de voorwaarden minstens 15 dagen
  van tevoren wordt gemeld (P2B-verordening 2019/1150, artikel 3). **Die code bestaat
  niet.** Er is geen commando dat zakelijke verkopers mailt bij een versiebump. Vandaag
  is dat onschadelijk, want op 31-08 stonden alle 296 leden op `private` en is er nul
  zakelijke verkoper. **Dit moet er zijn vóór de eerste zakelijke verkoper zich
  aanmeldt**, en dus zeker vóór de MSP-werving. Een belofte in een juridisch document
  zonder code eronder is een schuld; deze staat hier zodat hij een naam heeft.
- **DAC7**: er lopen geen betalingen over het platform, dus er valt niets te
  rapporteren. Volledige analyse in `docs/dac7-position.md`. Zakelijke verkopers
  veranderen daar niets aan.
- **Aantallen** (`quantity`) gaan over identieke exemplaren. Verschillen in specs of
  staat → aparte advertenties. Die grens staat in de hint bij het veld en hoort daar.
- **Feature flags** in `config/cloudmarktplaats.php`. `features.deals` staat aan op
  productie (geen env-override).
- **De koper koppelen aan een verkoop**: "Markeer als verkocht" is 1 knop en legt
  altijd een `transaction` vast, ook zonder koper. De koper vult zichzelf in via
  een claim-link (`/deal/{token}`, 30 dagen, eenmalig) die de **verkoper zelf** in
  zijn antwoordmail plakt, wij kennen het adres van de koper niet en kunnen hem
  dus niet mailen. Ontwerp in
  `docs/superpowers/specs/2026-08-21-koper-koppeling-design.md`. Het oude
  gebruikersnaamveld vroeg om iets wat de verkoper structureel niet kon weten; dat
  meldde een verkoper zelf op 21-08.

## Support is 1 persoon, en dat moet ergens staan

Op 21-08 zegde een lid zijn account op met: geen verwijderknop, geen supportadres,
en een GitHub-melding die 29 dagen onbeantwoord bleef. Alle drie klopten. De
duurste van de drie was de derde: er stond **nergens** dat hier 1 onbetaalde
maintainer zit, dus hij mocht redelijkerwijs aannemen dat iemand meekeek.

Dat staat nu in `SUPPORT.md`, in de FAQ en onder het contactblok in de footer.
**Houd die drie gelijk** als de situatie verandert, een verwachting die je 1
keer uitspreekt en daarna laat verlopen is erger dan geen verwachting.

Afgehandeld op 21-08: account gewist (rijen én fotobestanden geverifieerd),
bevestigingsmail door Nick zelf verstuurd, en issues #9, #10 en #11 beantwoord
en gesloten. **Niet nogmaals mailen**, zie de waarschuwing onder "Mail".

De les die breder geldt: dit platform verkoopt "elke claim is in code te
controleren". Het privacybeleid beloofde al maanden dat een advertentie blijft
"tot je hem verwijdert" én dat je recht op verwijdering hebt, terwijl beide
knoppen niet bestonden. **Als je een belofte in een juridisch document zet, zoek
dan de code die hem waarmaakt, of haal de belofte eruit.**

## Verwijderen: wat de code echt doet

- `Listing` én `User` gebruiken **SoftDeletes**. Een gewone `delete()` zet alleen
  `deleted_at`, en dan vuren de ON DELETE CASCADEs *niet*. Van buiten ziet dat er
  identiek uit, weg uit elke query, terwijl de rijen en de foto's blijven staan.
  Erasure is `forceDelete()`, en dat is precies wat de tests afdwingen.
- `PhotoFileEraser` wist per **map**, niet per samengestelde bestandsnaam. De
  extensie van `original.{ext}` komt uit de `mime`-kolom, en op de oudste
  homelab-rijen klopt die niet met de schijf (kolom `image/webp`, bestand
  `original.jpg`). Bij de eerste echte verwijdering op productie bleef daardoor de
  foto van een verwijderd lid online staan. Raad nooit een bestandsnaam.
- `archived` was tot 21-08 terminaal én onbereikbaar: nul aanroepers. Nu is het de
  knop "Offline halen", met `archived → draft` als weg terug. Terug naar `draft`
  en niet naar `published`, zodat moderatie bindend blijft.

- **Foto's ordenen en verwijderen (31-08).** De wizard kende alleen toevoegen, dus
  een verkeerd gekozen foto kostte je de hele advertentie. Ramon Fincken meldde
  dat. Nu zit het in `ListingPhotoManager`. Twee dingen die je moet weten voor je
  eraan zit:

  **`(listing_id, position)` is uniek.** Twee foto's kunnen dus niet even tegelijk
  dezelfde plek dragen, en een rechttoe rechtaan omwisseling klapt op de
  constraint. De ruil loopt daarom via positie 0: de kolom is een unsigned
  tinyint en posities beginnen bij 1, dus 0 is de enige veilige tussenstap.

  **Na verwijderen worden de gaten gesloten.** `submit()` telt de volgende upload
  verder vanaf `max(position)`, dus een gat in de nummering laat een nieuwe foto
  op de verkeerde plek landen.

  De laatste foto van een **gepubliceerde** advertentie blijft staan, met een
  melding die naar "Offline halen" wijst. Een fotoloze advertentie die live is,
  is precies de fotobug die in juli zes dagen onzichtbaar bleef. Bij een concept
  mag het wel.

- **`Wizard::saveDraft()` degradeerde stilletjes**, opgelost 22-08. De
  step-1-payload bevatte `'state' => 'draft'` en ging via `fill()->save()`, dus
  buiten de state machine om: wie een *gepubliceerde* advertentie ging bewerken
  haalde hem stil offline, en brak hij het bewerken af dan bleef dat zo. Drie
  rijen stonden zo op `draft` mét een gevulde `published_at`; die zijn
  teruggezet. Nu krijgt alleen een *nieuwe* advertentie `draft` mee, en een
  bestaande houdt zijn toestand, tenzij de moderatievlag aan staat, want dan
  hoort een bewerking wél opnieuw langs een mens.

  Let op de tweede helft: `submit()` slaat de overgang over als de advertentie al
  `published` is. Zonder die afslag krijgt de verkoper een "state"-fout op een
  bewerking die gewoon geslaagd is, want `published → pending_review` bestaat niet.

## Mail

SMTP is Hostinger, geauthenticeerd als `noreply@cloudmarktplaats.nl`, een andere
afzender wordt vermoedelijk geweigerd. Zet daarom `replyTo` op
`info@cloudmarktplaats.nl` bij alles wat een antwoord verdient.

**Nick mailt soms zelf vanaf `admin@cloudmarktplaats.nl`.** Op 19-08 kreeg een
verkoper daardoor twee bijna identieke mails. Stem af wie verstuurt vóór je iets de
deur uit doet.

**Stempelen mag de klok van de rij niet vooruitzetten.** Doe zo'n update via
`DB::table(...)`, niet via `Listing::query()->update()`: die laatste zet ook
`updated_at`. Op 23-08 vielen tien vastgelopen concepten daardoor uit de meting
`concepten_zonder_foto`, die telt alleen concepten ouder dan 24 uur, en meldde
de dagelijkse mail "Geen signalen" terwijl er niets was opgelost. Een mail
versturen is geen activiteit van de verkoper. Twee tests in
`DailyIntegrityCheckTest` houden dit vast.

**Een commando dat mensen mailt, noteert dát ook.** `listings:notify-photo-bug`
deed dat niet, en op 22-08 was daardoor niet meer vast te stellen of de lichting
van 14 juli de mail ooit gekregen had, dus ook niet of opnieuw draaien dezelfde
mensen twee keer zou lastigvallen. Sinds 22-08 stempelt hij
`photo_bug_notified_at`, ná een geslaagde verzending en nooit tijdens een
`--dry-run` (stempelen op een proefdraai slaat de echte mail voorgoed over).
Bouw je een nieuwe eenmalige mailronde, neem die markering dan meteen mee.

Terugkerende mail loopt via `listings:remind-drafts` (dagelijks 10:00, 1
herinnering per concept via `draft_reminded_at`). Draai hem **altijd eerst met
`--dry-run`**: rommelconcepten zijn niet automatisch te herkennen, daar hoort een
mens naar te kijken. `--exclude=<user-id>` slaat iemand over.

## De mailinglijst

Ontwerp: `docs/superpowers/specs/2026-08-31-mailinglijst-design.md`. Wat hier
staat volgt niet uit de code.

**`confirmed_at` is het enige gezaghebbende veld.** Een rij kan tegelijk
bevestigd zijn én een levend `confirm_token` dragen: dat is een wijziging die
in `pending_changes` staat te wachten op de klik van de eigenaar. Lees
`confirm_token !== null` dus nooit als "nog niet bevestigd"; filter altijd op
`confirmed_at` (de scope `confirmed()`). Wie dat verwart, houdt mail tegen bij
iemand die er gewoon op staat, of stuurt hem juist naar iemand die nooit
klikte.

**Wie zich afmeldde, blijft afgemeld.** Een bevestigde rij met een gevulde
`unsubscribed_at` wordt door `subscribe()` niet meer aangeraakt: geen
geparkeerde wijziging, geen vers token, dus ook geen bevestigingsmail. Anders
kan een vreemde die het adres intikt ons laten mailen naar iemand van wie is
vastgelegd dat hij nee zei. Terugkomen kan langs de herstelknop of via het
profiel van een geverifieerd lid. Bouw geen pad dat daar omheen gaat.

**De rem op de nieuwsbrief staat in `mail_editions`, niet op de abonneerij.**
Eerder las hij `max(updates_sent_at)` over de abonnees, en die rijen verdwijnen
hard: `AccountRemovalService` doet `forceDelete()` en de FK cascadeert. 1 lid
dat zijn account wiste, wiste zo de stempel van de hele nieuwsbrief mee en
zette de rem weer open. `updates_sent_at` blijft "wanneer kreeg deze persoon
iets", maar is niet meer de bron van de rem. Elke volgende
verzendbeperking hoort in een eigen tabel te staan, niet in een kolom die met
een gebruiker mee kan verdwijnen.

**`offers_sent_at` is het ijkpunt van het venster, niet alleen een
ontvangstbewijs.** `mail:offers` rekent vanaf `offers_sent_at ?? created_at`.
Geeft iemand opnieuw toestemming voor aanbod (herstelknop of profiel), dan
wordt dat ijkpunt ververst, anders komt de hele achterstand in 1 mail, en dat
is een catalogus in plaats van een nieuwsbericht. Alleen bij de overgang van
uit naar aan: verversen bij elke wijziging laat een week stil verdwijnen.

**`features.mail_list` (`FEATURE_MAIL_LIST`) staat uit tot de LinkedIn-poll
over gevraagd/gezocht gesloten is.** De tekst naast het vinkje belooft mail
over nieuw aanbod in je categorieën, en dat *is* de zoekalert waar die poll
over gaat; er staat publiek dat eerst de beste van de 2 gebouwd wordt. De vlag
stopt het formulier, het profielscherm en beide verzendcommando's. Afmelden
blijft er bewust buiten: art. 11.7 lid 4 Tw geldt ook voor mail die al
verstuurd is toen de vlag nog aan stond.

**De versiebump van de privacyverklaring is bewust nog niet gedaan.** De
nieuwe tekst gaat mee als inhoud van de bestaande versie 1.0.0: de seeder
ververst de markdown en laat `published_at` staan, dus er komt geen nieuw
akkoordverzoek. Een echte bump (1.0.0 → 1.1.0, via het Filament-paneel) zet bij
elk lid wél zo'n verzoek klaar, en dat wil je 1 keer doen. Hij hoort daarom
gebundeld te worden met de nog openstaande ToS-tekst voor zakelijke verkopers.
Dat is Nicks beslissing, niet die van de volgende bouwer.

**`OAuthController` vuurt sinds deze branch een `Verified`-event** dat hij
eerder niet vuurde: hij zette `markEmailAsVerified()` en zweeg, dus de rest van
de app hoorde nooit dat het adres bewezen was. Let op wat dat betekent voor een
toekomstige listener: een listener die aanneemt "`Verified` betekent dat iemand
op een link in zijn mail klikte" heeft het bij OAuth mis. Daar komt het bewijs
van de identiteitsprovider, zonder klik van de gebruiker in onze mail.

## Waar de strategie ligt

`launch/` staat in `.gitignore` en hoort daar te blijven, dat is werkmateriaal, geen
publiek document.

- `launch/doelgroep-personas.md`: zeven persona's met behoeften, angsten en
  pleziertjes, onderbouwd met echte LinkedIn-reacties en platformcijfers
- `launch/social-strategie-2026-08.md`: postplan met kant-en-klare copy, en de vijf
  regels die uit het gemeten bereik volgen
- `launch/social-media-posts.md`: archief van de lanceercampagne

Kern daaruit: posts die over de lezer gaan halen 10–25× het bereik van posts over het
platform. En de aanbodkant zit op LinkedIn, de vraagkant op Tweakers/Reddit/Discord,
alleen op LinkedIn posten levert verkopers zonder kopers.

## Toon

Nederlands, kort, tweede persoon, geen marketingtaal. Eerlijk over wat stuk is: de
`docs/known-gaps.md` en de reacties onder posts zijn de plek waar dat hoort, en die
eerlijkheid is een deel van de propositie. Claims worden onderbouwd of ze gaan eruit.
