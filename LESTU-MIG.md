# Fjölskyldurammi

Stafrænn myndarammi í vafra. Allir í fjölskyldunni opna sömu slóð á sínum skjá og myndirnar rúlla þar. Hver sem hefur 4 stafa PIN-númerið getur sent inn myndir úr símanum, og þær birtast á öllum römmum innan hálfrar mínútu.

## Uppsetning (um 10 mínútur, gert einu sinni)

1. Farðu á https://supabase.com og stofnaðu ókeypis aðgang. Búðu svo til nýtt verkefni („New project“), t.d. `fjolskyldurammi`, og veldu svæði í Evrópu (t.d. Frankfurt).
2. Opnaðu **SQL Editor** í vinstri valmyndinni. Afritaðu allt úr `uppsetning.sql` þangað inn, **breyttu PIN-númerinu** (línan merkt `<<< PIN`) og ýttu á **Run**.
3. Farðu í **Project Settings → API** (eða „Connect“) og afritaðu tvennt:
   - **Project URL** (t.d. `https://abcd1234.supabase.co`)
   - **anon / publishable key**. Ekki `service_role` / secret lykilinn.
4. Settu þetta tvennt inn í `config.js`.
5. Á GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.

## Slóðir
- Ramminn: `https://<notandi>.github.io/myndarammi/`
- Bara senda mynd: `https://<notandi>.github.io/myndarammi/?senda`

## Ráð fyrir skjáinn
- Gömul spjaldtölva eða sími: opnaðu slóðina, ýttu á „allur skjár“ og settu í hleðslu. Síðan reynir að halda skjánum vakandi. Ef hann slekkur samt á sér, stilltu „Screen timeout“ á lengsta tíma.
- iPad/iPhone: Deila → „Bæta á heimaskjá“ gefur rammann á fullum skjá.
- Sjónvarp: opnaðu slóðina í vafra sjónvarpsins.
- Á tölvu: örvalyklar fletta, bil setur í bið, `f` gefur allan skjá.

## Breyta PIN
Í SQL Editor í Supabase: `update leynd.stillingar set pin = '5678';`

## Pláss
Ókeypis Supabase gefur 1 GB. Myndir eru minnkaðar í 2048 px fyrir sendingu (um 300–600 KB hver), sem dugar fyrir nokkur þúsund myndir. Athugið að Supabase setur ókeypis verkefni í dvala eftir viku án notkunar. Ramminn sjálfur heldur því vakandi á meðan hann er í gangi.
