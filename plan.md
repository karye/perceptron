**Skapa en interaktiv perceptronsimulator i en enda HTML-fil med inbäddad CSS och Vanilla JavaScript.**

**Syfte och målgrupp:**
Applikationen ska användas av 16-åriga gymnasieelever. Målet är att på under fem minuter demonstrera hur en tidig AI-modell (perceptron) tränas, och hur begränsad träningsdata leder till överanpassning (overfitting). Sidan måste vara extremt pedagogisk, snygg och intuitiv att använda.

**Krav på gränssnitt och upplevelse:**

* **Tydlig process:** Guida användaren visuellt genom numrerade steg (1. Lär in A, 2. Lär in skräp, 3. Träna, 4. Testa).
* **Visuell feedback:** Knappar ska byta tillstånd eller färg när ett steg är avklarat.
* **Interaktivt rutnät:** Ett 8x8 klickbart rutnät. Det ska stödja "klicka och dra" för att snabbt rita.
* **Statusfält:** En panel som förklarar exakt vad modellen gör med enkel text, utan att visa den underliggande matematiken.

**Tekniska specifikationer (kodlogik):**

* **Arkitektur:** En enskild perceptron. Inga dolda lager och inga externa bibliotek (exempelvis TensorFlow).
* **Indata:** 64 noder (från 8x8 rutnätet). Värdena ska representeras som $1$ (aktiverad) eller $0$ (inaktiv).
* **Vikter och bias:** Skapa en array med 64 vikter (startvärde $0$) och en variabel för bias (startvärde $0$).
* **Hyperparametrar:** Sätt inlärningshastigheten ($\alpha$) till $0.1$. Träningsloopen ska köra över den insamlade datan i cirka 500 till 1000 epoker.
* **Aktiveringsfunktion:** Använd en enkel Heaviside-stegfunktion där utdatan blir $1$ om summan är $\ge 0$, annars $0$.
* **Inlärningsregel:** Vid felaktig gissning, uppdatera vikterna enligt $w_i = w_i + \alpha \times (y_{target} - y_{pred}) \times x_i$. Uppdatera bias enligt $b = b + \alpha \times (y_{target} - y_{pred})$.

**Designkrav:**

* Skapa ett tilltalande gränssnitt med ren CSS och CSS-variabler för ett konsekvent färgtema.
* Implementera mjuka skuggor, rundade hörn och tillräckligt med whitespace (luft) för att minimera kognitiv belastning för eleverna.

---

