# Menel Simulator — M5Cardputer Edition

**EN:** A rich 2.5D open-world city & life simulation game built for **M5Stack Cardputer / Cardputer-Adv** (ESP32-S3). The game uses Polish wording by default, with a built-in instant toggle to switch the entire interface to English at any time (`[U]`). Packed with a dynamic Day/Night cycle, deep economy, electric scooters, sandbox Build Mode, local flash saves, and Global Wi-Fi Multiplayer.

**PL:** Rozbudowany symulator życia i miasta w 2.5D z otwartym światem, stworzony na **M5Stack Cardputer / Cardputer-Adv** (ESP32-S3). Gra domyślnie posiada polskie napisy i słownictwo, ale w każdej chwili można jednym kliknięciem przełączyć cały interfejs na język angielski (`[U]`). Oferuje dynamiczny cykl dnia i nocy, rozbudowaną ekonomię, hulajnogi elektryczne, tryb budowania, lokalny zapis gry oraz globalny tryb Multiplayer przez Wi-Fi.

---

## Key Features / Główne funkcje

### 1. Open City & Survival Mechanics / Otwarte miasto i mechaniki przetrwania
- **5 Survival Stats / 5 pasków statystyk:** Manage Health (`HP`), Hunger (`GL`), Energy (`EN`), Hygiene (`HG`), and Sobriety (`TR`).
- **Dynamic Day & Night Cycle / Cykl Dnia i Nocy:** Seamless transitions between Morning, Day, Evening, and Night. At night, street lamps light up the city and electric scooters turn on their front headlights.
- **City Patrols & NPCs / Patrole i przechodnie:** Interact with pedestrians for spare change, search dumpsters for cans and bottles, wash up in fountains, or rest on benches to recover energy.

### 2. Economy, Jobs & Investments / Ekonomia, praca i inwestycje
- **12 Interactive Buildings / 12 interaktywnych budynków:** Visit Żabka 24H, Scrapyard (Skup Złomu), Kebab Ali, Pharmacy 24H (Apteka), Pawnshop (Lombard), Construction Site (Budowa), Clothing Store (Ubrania), Dog Shelter (Schronisko), Scooter Shop (Salon KuKirin), City Hall (Urząd), Casino 777, and the ZULCOIN Exchange.
- **Passive Businesses / Pasywne biznesy:** Buy and upgrade 6 different businesses (`[B]`) that generate steady hourly income.
- **Crypto & Casino / Giełda i Kasyno:** Trade ZULCOIN at live fluctuating prices or test your luck in Slots, Roulette (Red / Green 0), and Blackjack 21.

### 3. Vehicles, Pets & Sandbox Mode / Pojazdy, psy i tryb budowania
- **Electric Scooters / Hulajnogi elektryczne:** Buy and ride 4 models (KuKirin G2 Pro, G2 Master, G4, G4 Max) with distinct top speeds and night headlights (`[V]`).
- **Companion Dogs / Psy towarzyszące:** Adopt dogs that help you scavenge cans and protect you from city patrols.
- **Build Mode & Custom Worlds / Tryb budowania i światy:** Unlock Build Mode (`[G]`) to place 25 different tiles, decorations, NPCs, and fully functional buildings anywhere on the map, or generate an empty sandbox world (`[H]`).

### 4. Global Wi-Fi Multiplayer / Globalny Multiplayer przez Wi-Fi
- **Play Worldwide / Graj z ludźmi z całego świata:** Connect via 2.4 GHz Wi-Fi using your in-game Smartphone (`[T]`).
- **Host or Join / Twórz lub dołączaj do pokoi:** Create open servers or password-protected private rooms, or browse the live global server list.
- **Live Chat & Moderation / Czat na żywo i panel hosta:** Talk with other players in real time (`[Y]`). Server hosts can wipe the map, rename the room, change/remove passwords, kick specific players from a live player list, or close the server.

### 5. Bilingual UI & Flash Save / Dwujęzyczność i zapis gry
- **Instant Language Switch / Szybka zmiana języka:** Default Polish wording with full English translation available anytime in Settings (`[U]`).
- **Persistent Save / Zapis w pamięci:** Save (`[Z]`) and load (`[L]`) your Singleplayer progress, inventory, money, and custom buildings directly to the device's internal flash memory.

---

## Controls / Sterowanie

| Key / Klawisz | Action (EN) | Akcja (PL) |
| :--- | :--- | :--- |
| `W` `A` `S` `D` / Arrows | Move / Navigate menus | Poruszanie się / Nawigacja w menu |
| `E` / `ENTER` | Interact / Enter building / Confirm | Interakcja / Wejście do budynku / Zatwierdź |
| `DEL` / `BtnA (G0)` | Close menu / Cancel | Zamknij okno / Anuluj |
| `I` | Open Inventory (Bag) | Otwórz plecak (Ekwipunek) |
| `B` | Passive Businesses menu | Menu pasywnych biznesów |
| `V` | Mount / Dismount Scooter | Wsiądź / Zejdź z hulajnogi |
| `T` | Open Smartphone (MP & Delivery) | Otwórz Smartfon (Multiplayer i dostawy) |
| `Y` | Multiplayer Live Chat | Czat na żywo w Multiplayerze |
| `M` | Toggle City Minimap | Otwórz / Zamknij minimapę miasta |
| `G` | Toggle Build Mode | Włącz / Wyłącz tryb budowania |
| `H` | World Manager (Save/Load/Empty) | Zarządzanie światami |
| `C` | Enter Promo Code | Wpisz tajny kod |
| `Z` / `L` | Quick Save / Load (Singleplayer) | Szybki zapis / wczytanie (Singleplayer) |
| `U` | Settings (Language PL/EN, Sound) | Ustawienia (Język PL/EN, Dźwięk) |
| `R` | Reset Game | Reset gry |

---

## Installation (M5Launcher) / Instalacja

1. Download Menel_Simulator from the **Releases** section.
2. Copy the `.bin` file onto the microSD card of your M5Cardputer / Cardputer-Adv.
3. Turn on the device, open **M5Launcher**, go to `SD` -> select your file -> choose `Install` or `Load`.

---

## Disclaimer & Legal Notice / Wyłączenie odpowiedzialności

- **EN:** This software is provided strictly for educational, parody, and entertainment purposes ("AS IS") under the MIT License. All brand names, product names, and references appearing in the game are used purely in a satirical and fictional context and belong to their respective owners. The author does not operate any private servers, does not collect, store, or process any user data, and does not moderate traffic on public MQTT brokers. The author assumes zero responsibility or liability for any user-generated content (including nicknames, server names, or chat messages) or any interactions between users. This game contains humorous references to alcohol and mild, fictional cartoon violence. There is no graphic blood or realistic injury. Alcohol and fights are parody/game mechanics, not encouragement to reproduce these behaviors in real life. Multiplayer includes player-generated nicknames and live chat; users may encounter unmoderated or inappropriate content. Do not share personal information.

- **PL:** To oprogramowanie jest udostępniane wyłącznie w celach edukacyjnych, parodystycznych i rozrywkowych („tak jak jest”) na licencji MIT. Wszystkie nazwy marek i produktów występujące w grze zostały użyte wyłącznie w kontekście satyrycznym oraz fikcyjnym i należą do ich prawowitych właścicieli. Autor nie prowadzi własnych serwerów, nie zbiera, nie przechowuje ani nie przetwarza żadnych danych użytkowników i nie moderuje ruchu na publicznych brokerach MQTT. Autor nie ponosi żadnej odpowiedzialności za treści tworzone przez użytkowników (w tym nicki, nazwy serwerów czy wiadomości na czacie) ani za jakiekolwiek interakcje między graczami. Gra zawiera humorystyczne odniesienia do alkoholu oraz łagodną, fikcyjną przemoc o klockowym, kreskówkowym charakterze. Nie przedstawia krwi ani realistycznych obrażeń. Alkohol i walki są elementami parodii i mechanikami gry, a nie zachętą do odtwarzania ich w prawdziwym życiu. Multiplayer oferuje nicki i czat tworzone przez graczy, dlatego mogą pojawić się niemoderowane lub nieodpowiednie treści. Nie udostępniaj danych osobowych.

## Player Moderation / Moderacja graczy
- **EN:** Players should use passwords for private rooms and report/block abusive users. The host can kick players and close the server.

- **PL:** Gracze mogą korzystać z hasła w pokojach prywatnych oraz zgłaszać lub blokować obraźliwie zachowujące się osoby. Gospodarz pokoju może wyrzucać graczy i zamknąć serwer.

## Informacje o treści / Content Notice
