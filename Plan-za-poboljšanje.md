## Repository sloj + dependency injection
CharterInfoViewModel trenutno zove APIServiceManager.shared direktno iz svojih metoda — to je i uzrok primedbe na arhitekturu, i razlog zašto ga nismo mogli testirati. Uvodimo protokol (npr. CharterRepositoryProtocol) i ubrizgavamo ga kroz init, isto kao što je APIClientProtocol već urađeno za CheckoutViewModel još na početku.

## Jedna generička fetch funkcija umesto četiri
getCharterInfo, getPackages, getCharterPhotos, getPackageAvailabilities skoro identično ponavljaju: sastavi URL, proveri status, dekoduj kroz APIResponse<T>. Svodimo na jednu generičku fetch<T>(endpoint:) funkciju i APIEndpoint enum sa slučajevima po endpoint-u — tačno onaj obrazac koji smo imali u originalnom scaffold-u na početku, samo ga sada stvarno dovodimo do kraja.

## Popravka validacije isteka kartice
isExpiryValid trenutno proverava samo format (MM/YY, mesec 1–12) — ne proverava da li je datum već prošao. Dodajemo tu proveru. Luhn provera broja kartice je opciona nadogradnja ako ostane vremena — realan, ali ne kritičan dodatak.

## Ugradnja dark mode i locale-date ispravki
Dark mode i regionalni format datuma smo već identifikovali i rešenja smo već pripremili u ovom razgovoru — ovde ih samo stvarno ugrađujemo u projekat, ovog puta pre nego što se smatra "završenim", ne posle.

## Keyboard next/previous toolbar
Numerička tastatura (broj kartice, expiry, CVV) nema Next dugme po default-u — svesno smo ovo izostavili zbog vremena u originalnom roku. Sad kad je fokus na kompletnosti, ima smisla da se uradi — imamo već spreman ~15-linijski pristup od ranije.

## Proširi test pokrivenost i na CharterInfoViewModel
Tek kad CharterInfoViewModel zavisi od protokola (korak 1), možemo da mu ubacimo mock repository u testu i pokrijemo isAvailable/unavailabilityReason logiku — nešto što ranije fizički nismo mogli da testiramo.