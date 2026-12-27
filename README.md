# Menel Simulator — M5Cardputer Edition

**EN:** A rich 2.5D open-world city & life simulation game built for **M5Stack Cardputer / Cardputer-Adv** (ESP32-S3). The game uses Polish wording by default, with an instant toggle to switch the entire interface to English anytime (`[U]`). Packed with a dynamic Day/Night & Weather cycle, deep economy, cars, electric scooters, custom home furnishing, SD card saves, and Global Wi-Fi Multiplayer.

**PL:** Rozbudowany symulator życia i miasta w 2.5D z otwartym światem, stworzony na **M5Stack Cardputer / Cardputer-Adv** (ESP32-S3). Gra domyślnie posiada polskie napisy i słownictwo, ale w każdej chwili można jednym kliknięciem przełączyć cały interfejs na język angielski (`[U]`). Oferuje dynamiczny cykl dnia, nocy i pogody, rozbudowaną ekonomię, samochody, hulajnogi elektryczne, własny dom do umeblowania, zapis na kartę SD oraz globalny tryb Multiplayer przez Wi-Fi.

## Key Features / Główne funkcje

### 1. Open City, Weather & Survival / Otwarte miasto, pogoda i przetrwanie
* **5 Survival Stats / 5 pasków statystyk:** Manage Health (`HP`), Hunger (`GL`), Energy (`EN`), Hygiene (`HG`), and Sobriety (`TR`). Eating food restores both Hunger and HP, while walking on foot slowly drains Energy and Hunger.
* **Dynamic Day/Night & Weather / Cykl Dnia, Nocy i Pogody:** Smooth transitions between Morning, Day, Evening, and Night (with street lamps and vehicle headlights), plus dynamic Sun, Rain, and Snow weather effects.
* **City Patrols & Street Fights / Patrole i walki:** Interact with pedestrians (`[E]`), search dumpsters, wash in fountains, rest on benches, or defend yourself in street fights (`[X]`).

### 2. Economy, Jobs & Investments / Ekonomia, praca i inwestycje
* **14 Interactive Buildings / 14 interaktywnych budynków:** Visit Żabka 24H, Scrapyard (Skup Złomu), Kebab Ali, Pharmacy 24H (Apteka), Pawnshop (Lombard), Construction Site (Budowa), Clothing Store (Ubrania), Dog Shelter (Schronisko), Scooter Shop (Salon KuKirin), Car Dealer (Komis Aut), City Hall (Urząd), Casino 777, ZULCOIN Exchange, and Your Home (`TWOJ DOM`).
* **Passive Businesses / Pasywne biznesy:** Buy and upgrade 6 businesses (`[B]`) generating hourly passive income.
* **Crypto & Casino / Giełda i Kasyno:** Trade ZULCOIN at live prices or play Slots, Roulette (Red / Green 0), and Blackjack 21.

### 3. Vehicles, Custom Home & Sandbox / Pojazdy, własny dom i tryb budowania
* **Cars & Electric Scooters / Auta i hulajnogi:** Buy and drive 4 cars (`[F]`: Fiat Seicento, VW Passat B5 TDI, BMW E46 330i, Audi RS6 VIP) and 4 electric scooters (`[V]`: KuKirin G2 Pro, G2 Master, G4, G4 Max) with night headlights.
* **Buy & Furnish Your Home / Kup i umebluj własny dom:** Purchase your house at City Hall for `300,000 zl`, step inside (`[E]`), and press `[J]` to buy and place 16 functional and decorative furniture items anywhere inside (beds, Golden VIP Bed, WC, shower, fridge, stove, TV, PC, safe, and more).
* **Sandbox Build Mode / Tryb budowania:** Unlock outdoor Build Mode (`[G]`) to place 26 tiles, NPCs, and buildings anywhere on the map, or manage custom worlds (`[H]`).

### 4. Global Wi-Fi Multiplayer / Globalny Multiplayer przez Wi-Fi
* **Built-in Wi-Fi Scanner & Global Rooms / Skaner Wi-Fi i pokoje:** Scan and connect to 2.4 GHz Wi-Fi via your Smartphone (`[T]`), create open or password-protected servers, or join global rooms.
* **Live Chat & Host Panel / Czat na żywo i panel hosta:** View chat history and talk in real time (`[Y]`, close with `ESC`). Hosts can wipe the map, rename the room, change/remove passwords, kick players, or close the server.

### 5. Bilingual UI & microSD Save / Dwujęzyczność i zapis na kartę SD
* **Instant Language Switch / Zmiana języka:** Switch between Polish and English anytime in Settings (`[U]`).
* **microSD Card Save (`MenelSaves.txt`) / Zapis na karcie microSD:** Save and load your Singleplayer progress, money, inventory, home interior, outdoor buildings, and Wi-Fi configuration in Settings (`[U]`) with a confirmation prompt (`[T/Y]` / `[N]`).

## Promo Codes / Tajne kody
Press `[C]` in-game to redeem promo codes:
* **`XMAS10K`** — `+10,000 zl` starting bonus (one-time use per save).

## Controls / Sterowanie
* **`W A S D` / Arrows:** Move / Navigate menus / Move build cursor (Poruszanie się / Nawigacja)
* **`E` / `ENTER`:** Interact / Enter or exit buildings / Confirm (Interakcja / Wejście i wyjście z budynków / Zatwierdź)
* **`X`:** Punch / Street fight (Cios / Walka wręcz)
* **`DEL` / `BtnA (G0)`:** Close menu / Cancel (Zamknij okno / Anuluj)
* **`I`:** Open Inventory / Bag (Otwórz plecak)
* **`B`:** Passive Businesses menu (Menu pasywnych biznesów)
* **`V`:** Mount / Dismount Electric Scooter (Wsiądź / Zejdź z hulajnogi)
* **`F`:** Enter / Exit Car (Wsiądź / Wysiądź z samochodu)
* **`J`:** Furnish Home — works **only inside** your house (`[Q]`/`[E]` select, `[SPACE]` buy & place) (Meblowanie domu — działa **tylko w środku** domu)
* **`G`:** Outdoor Build Mode — works **only outside** (`[Q]`/`[E]` select, `[SPACE]` place) (Tryb budowania — działa **tylko na podwórku**)
* **`T`:** Open Smartphone — MP, Wi-Fi scanner, delivery, save (Otwórz Smartfon)
* **`Y`:** Open Multiplayer Live Chat (`ESC` / `Fn + ~` to close) (Otwórz czat MP, zamknięcie `ESC`)
* **`M`:** Toggle City Minimap (Minimapa miasta)
* **`H`:** World Manager (Zarządzanie światami)
* **`C`:** Enter Promo Code (Wpisz kod promocyjny)
* **`U`:** Settings — Language PL/EN, Sound, Save/Load `MenelSaves.txt` & Reset Game with confirmation (Ustawienia — Język, Dźwięk, Zapis/Wczytanie i Reset z potwierdzeniem)

## Installation (M5Launcher) / Instalacja
1. Download the latest `Menel_Simulator` `.bin` file from the **Releases** section.
2. Copy the `.bin` file onto the microSD card of your M5Cardputer / Cardputer-Adv.
3. Turn on the device, open **M5Launcher**, go to `SD` -> select the `.bin` file -> choose `Install` or `Load`.

## Security Warning & Legal Notice / Ostrzeżenie bezpieczeństwa i wyłączenie odpowiedzialności
* **SECURITY WARNING (`MenelSaves.txt`) / OSTRZEŻENIE BEZPIECZEŃSTWA:**

  * **EN:** **NEVER share, send, or show your `MenelSaves.txt` file to anyone!** This save file is stored locally on your microSD card and contains your saved Wi-Fi network name (SSID) and Wi-Fi password in plain text so you do not have to re-type them. Keep your save file strictly private.

  * **PL:** **NIGDY nikomu nie podawaj, nie wysyłaj ani nie pokazuj swojego pliku zapisu `MenelSaves.txt`!** Plik ten zapisuje się lokalnie na Twojej karcie microSD i przechowuje nazwę Twojej sieci Wi-Fi (SSID) oraz hasło do Wi-Fi w formie tekstowej, abyś nie musiał wpisywać ich ponownie. Zachowaj ten plik wyłącznie dla siebie!
* **Disclaimer / Wyłączenie odpowiedzialności:**

  * **EN:** This software is provided strictly for educational, parody, and entertainment purposes ("AS IS") under the MIT License. All brand names, product names, and references appearing in the game are used purely in a satirical and fictional context and belong to their respective owners. The author does not operate any private servers, does not collect, store, or process any user data, and does not moderate traffic on public MQTT brokers. The author assumes zero responsibility or liability for any user-generated content (including nicknames, server names, or chat messages) or any interactions between users. This game contains humorous references to alcohol and mild, fictional cartoon violence with no graphic blood or realistic injury. Multiplayer includes player-generated nicknames and live chat; users may encounter unmoderated content. Do not share personal information.

  * **PL:** To oprogramowanie jest udostępniane wyłącznie w celach edukacyjnych, parodystycznych i rozrywkowych („tak jak jest”) na licencji MIT. Wszystkie nazwy marek i produktów występujące w grze zostały użyte wyłącznie w kontekście satyrycznym oraz fikcyjnym i należą do ich prawowitych właścicieli. Autor nie prowadzi własnych serwerów, nie zbiera, nie przechowuje ani nie przetwarza żadnych danych użytkowników i nie moderuje ruchu na publicznych brokerach MQTT. Autor nie ponosi żadnej odpowiedzialności za treści tworzone przez użytkowników (w tym nicki, nazwy serwerów czy wiadomości na czacie) ani za jakiekolwiek interakcje między graczami. Gra zawiera humorystyczne odniesienia do alkoholu oraz łagodną, fikcyjną przemoc o klockowym charakterze bez krwi. Multiplayer oferuje nicki i czat tworzone przez graczy, dlatego mogą pojawić się niemoderowane treści. Nie udostępniaj danych osobowych.

* **Player Moderation / Moderacja graczy:**

  * **EN:** Players can protect private rooms with passwords, and room hosts can kick players or close the server at any time.

  * **PL:** Gracze mogą chronić prywatne pokoje hasłem, a gospodarz pokoju może w każdej chwili wyrzucić gracza lub zamknąć serwer.
