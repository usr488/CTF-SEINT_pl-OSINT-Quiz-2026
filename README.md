# OSINT Quiz 2026 – Writeup

## Once again, thank you so much for putting this together and taking me on this trip around the world—it was a lot of fun!

> **⚠️ Spoiler alert:** This document contains the full solutions (answer words and MD5 hashes) for
> [`seintpl/osintquiz` – 2026](https://github.com/seintpl/osintquiz/tree/main/2026).
> If you want to solve it yourself, stop reading here.
> Every solution is additionally hidden in a collapsible `<details>` block – click "Show solution" to open it.

---

## Step 1

> **📋 Task:**
> *Welcome, OSINT detectives! Your first task is to find the location where this photo was taken. You will see that it is a well-known address in a well-known city. But once you identify it, look once again at the mirror. Can you see a part of the store name? Once you know the address, finding this store should be easy, but... unfortunately it does not exist anymore. You have to dig deeper into the history of this place and find it. The small letters on the shop sign are the shop's website address. When it was still open, it had staff speaking foreign language and they even announced it on their website several years ago. 
Identify the language spoken by the staff that is mentioned on the old website and turn it into an MD5 hash to uncover the next task. Remember to turn the letters in the passphrase to lowercase before turning it into an MD5 hash.*

**Starting point:** Image search → Sherlock Holmes Museum, 221B Baker Street, London.

**Approach:**
1. Google Maps at the Holmes Museum: used "Show time ranges" to go through the photos up to 2025 – the clue is in a photo linked to `www.itsonlyrockenrolllondon.co.uk`.
2. The archived versions via archive.org revealed a note that there are **Japanese-speaking staff**.

<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `japanese`
- **MD5:** `8175469f5b7510febe85d18daa424a3f`

</details>

---

## Step 2

> **📋 Task:**
> *I heard a song lately... It was an old hit, in fact it was number 2 on a Dutch Top 40 chart in 1985, but only for one week. This chart was published exactly one week after the day called the Star Wars day. Did you know that the single with this song had a B-side with a strange recording? It mentioned many cities, but we will pick only one. Which one? A famous Englishman born on October 9, 1940, made a sound loop in 1968 that will point you to the position of the city on the abovementioned list. The previous year, before making the loop, that exact man was in that city, making a movie. 
The name of that movie is the key when turned into lowercase (leaving spaces in the title as they were) and then into an MD5 hash.*

**Clue:** "a day called Star Wars day" → **Star Wars Day = May 4**.

**Approach:**
1. Dutch Top 40, chart of the week containing May 4 (+1 week) → [top40.nl/top40/1985/week-19](https://www.top40.nl/top40/1985/week-19)
   - No. 2: *Everybody Wants To Rule The World* – Tears For Fears
   - B-side: *Pharaohs* (which contains a shipping forecast)
2. *Pharaohs* → John Lennon, born **9 October 1940**.
3. John Lennon, 1968: sound-loop experiment *Revolution 9*.
4. John Lennon, 1967: two films – *How I Won the War* (his only non-musical role) and *Magical Mystery Tour* (source: Wikipedia).
5. The shipping forecast in *Pharaohs* mentions **Plymouth**, where Lennon appears in *Magical Mystery Tour* (1967).

<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `magical mystery tour`
- **MD5:** `6110a0b2911a2ee5f5c27ac60aabe6fd`

</details>

---

## Step 3

> **📋 Task:**
> *Not far from that place you found, Playmouth there is a plaque saying that in a certain year nothing happened there. 
Well, actually a lot happened around that place and some very famous people lived there. On that same street, there is another plaque with a description of a man who was the first Englishman to describe two things we all know today. 
The name of the first thing he described is the key to the next step. Remember to turn the word into lowercase and then to an MD5 hash.*

**Clue:** Not far from Plymouth (from Step 2) → a plaque saying that in a certain year nothing happened here.

**Approach:**
1. The curious "Nothing happened here" stone in **New Street, The Barbican, Plymouth**: according to a local archaeologist, there actually *was* an explosion there in 1765.
   - [Plymouth Herald: "Spot the 'Nothing happened here' sign with a fascinating story"](https://www.plymouthherald.co.uk/news/history/spot-nothing-happened--something-1450921)
   - He looked up the date and found that a load of gunpowder barrels had accidentally caught fire.
2. Place in the database: **John Spark House** – [hmdb.org/m.asp?m=123940](https://www.hmdb.org/m.asp?m=123940)
3. He seems to be the fists person who described **Potato & Tobacco** → answer `potato`.

<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `potato`
- **MD5:** `8ee2027983915ec78acc45027d874316`

</details>

---

## Step 4

> **📋 Task:**
> *So, you found the potato! Let's move on then and travel along the northern segment of a fiber-optic system that has a name of a Greek deity of music. 
We have to start our travel from a place a little to the north from the location we were exploring in the previous steps and go about 13 000 kilometers west along this system. 
Our destination is in a big city that has a lot of great places. Let's pick a restaurant that serves a burger melt on grilled rye bread. 
If you search for such text in a specific search engine, you'll find out you get only one result. And when you visit that place using a street view function in a popular search engine, you can also see the person that made the photo! 
What color is the t-shirt that person is wearing? Use only the basic color name and add the number you can see on the newspaper laying on the nearby table, so the answer can look like:
yellow999
and turn it into an MD5 hash to go to the next step. *

**Clue:** The Greek god of music is **Apollo**.

**Approach:**
1. [globalnetworkmap.vodafone.com](https://globalnetworkmap.vodafone.com/) → route **Bude → Shirley, NY, United States**.
2. Shirley (NY) turned out to be a dead end. Searching for "New York" led to *Lovely's Old Fashioned* – but the photo there was the wrong place. It seems there really is a second burger shop in NY selling rye-bread burgers where the photographer is also in the picture. The newspaper didn't get me any further either – it just wasn't there – so I checked the hint for this step.

   ![Lovely's Old Fashioned, 942 Ninth Ave, NYC – Google Maps photo](images/step4.png)

   *The wrong lead: Lovely's Old Fashioned on Ninth Ave, with the Street View photographer visible in the window.*
3. The actual hint pointed to **[alltext.nyc](https://alltext.nyc/)**; searching there led to the correct menu.
4. After that it was a simple Street View search – the link on alltext.nyc even takes you straight there.

<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `blue25`
- **MD5:** `924a3bb9ccd1f5674172680f8bd29d3a`

</details>


---

## Step 5

> **📋 Task:**
> *The food was great, so now it's time for relaxing. And a perfect place to relax would be... a beach! 
Especially the one which you can find by a vast lake cut in half by the Albanian border. 
However, the very beach is not on the Albanian side. It is located half-way to the border from a town with a famous stone bridge. 
It was built where the river meets the lake and it's now acting as a gateway to a national park. 
From the beach you can see a small island with a monastery. 
If you look closely, you will find out that many people shared their photos on a spot near a pier on that beach. One of them even shared a song from their phone! 
The answer is the song’s album name (in lowercase) and length of the song written as mmss (mm - minutes and ss - seconds). If you make the key, which will look like:
whitealbum0123
remember to turn it into an MD5 hash.*

**Clue:** "a vast lake cut in half by the Albanian border" → **Lake Skadar / Skadarsko jezero** (there were three big lakes and one smaller one; the one split in half is Lake Skadar - best guess ;-)).

**Approach:**
1. **Murići Beach** (found via Google) – the bridge mentioned is the bridge at **Rijeka Crnojevića**.
2. Scrolled through the photos at the Murići photo spot: a phone photo of a song note
   *"blue maintain – the necks – unfold"*, taken at **16:04**, song length **15:22**, remaining time **5:37** → ends at **20:59**.

  <p align="center"><img src="images/step5.png" alt="Murici Beach Song Foto" width="400"></p>


<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `unfold2059`
- **MD5:** `c0ef7b89a040141850e138b25ae7067b`

</details>

---

## Step 6

> **📋 Task:**
> *You could listen to some music, but now let's explore some video content. We will start from the very beginning of an internet platform founded by an engineer born in 1979 in East Germany. If you can find the first ever video on this platform and check its contents, note the first word that can be heard on this video (as it is the first word ever published by this platform on the internet). 
Now that you have this word, find the location of the movie and search through the history timeline of this place. Somewhere there you will find a photo that has a title with just one word more than the movie title. Once you identify that word, join it with the first noted word using a hyphen writing them in lowercase, like: 
first-second 
and turn it into an MD5 hash to go to the next step.*

**Clue:** The first YouTube video → **"Me at the zoo"** (Jawed Karim, San Diego Zoo). The spoken word was "alright".

**Approach:**
1. Looked up the video to pin down the spoken word: "alright".
2. Location: **San Diego Zoo**. The zoo's history timeline is at [library.sandiegozoo.org/sdzg-history-timeline/](https://library.sandiegozoo.org/sdzg-history-timeline/).
3. There is a photo from the **1940s** titled **"Meet me at the Zoo"** → the second word is "meet".
4. (Small stumbling block: Google's captions suggested "all right"; after some trial and error `alright` was the one that worked.)

![Me at the zoo – YouTube subtitle "All right, so here we are, in front of the elephants"](images/step6_1.png)

*The video's subtitle spells it "All right" – the accepted answer word is `alright`.*

<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `alright-meet`
- **MD5:** `3efe97d934aea6344020930c120d77d7`

</details>


## Step 7

> **📋 Task:**
> *The place you explored has a vast history. Once there was even a concept to put a large structure along with the seals. You can see it on a historical map of this place in one of its magazines. Once you find the structure, take a look deeper into its history. Can you find her first name and the price paid by the people wanting to put her along with the seals?
Turn the name into lowercase and link it together with the price (without the currency and the commas) using a hyphen, like:
name-123000
and turn it into an MD5 hash. This is the pass to the next step.*

**Clue:** Step 6 paved the way – the entry on the same zoo timeline page.

**Approach:**
1. The history timeline states that the sailing ship **Star of India** was donated by **James W. Coffroth** to the Zoological Society as part of a planned aquarium. Linked article: [aquarium.pdf](https://library.sandiegozoo.org/wp-content/uploads/2020/04/aquarium.pdf)
2. The *Star of India* was built in **1863** as the **Euterpe** ([Wikipedia](https://en.wikipedia.org/wiki/Star_of_India_(ship))).
3. A group around reporter **Jerry MacMullen** bought the ship in **1926** for **$9,000** and brought her to San Diego ([oceanlight.com](https://www.oceanlight.com/log/star-of-india-the-worlds-oldest-seafaring-ship.html)).

<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `euterpe-9000`
- **MD5:** `470ae5d533b8197fec038f3f86687342`

</details>

---

## Step 8

> **📋 Task:**
> *The next clue was left in a strange format. Can you guess it?
U+1F4CC@平成10年2月7日
Turn the answer into lowercase and then into an MD5 hash.*

**Approach:**
1. `U+1F4CC` is a Unicode codepoint → [compart.com: U+1F4CC](https://www.compart.com/en/unicode/U+1F4CC) = **📌 Pushpin**.
2. The Japanese part `平成10年2月7日` (Heisei 10) = **7 February 1998**.
3. On 7 February 1998 the Winter Olympics opened in **Nagano** ([olympics.com](https://www.olympics.com/de/olympic-games/nagano-1998)).

<details>
<summary>🔒 Show solution</summary>

- **Answer word:** `nagano`
- **MD5:** `d508cbd6b13f9009dc482af7956e8ba9`

</details>

---

## Step 9
find out yourself ;-)


---

