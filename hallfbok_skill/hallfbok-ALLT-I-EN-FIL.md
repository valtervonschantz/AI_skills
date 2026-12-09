# Hållfbok – instruktioner + kunskapsbas (för ChatGPT/Gemini/annan AI)

Använd detta dokument som uppslagsverk när du löser uppgifter i Hållfasthetslära (KTH SE1010/SE1020). Delen 'KUNSKAPSBAS' längst ned motsvarar filen references/kunskapsbas.md som nämns i texten.


# /hallfbok – Hållfasthetslärans handbok som uppslagsverk

Skillen bygger på 32 fotograferade uppslag ur *Hållfasthetslärans handbok* (KTH) som användaren använder i
SE1010/SE1020. Allt nedan är data från boken (plus kursens konventioner) – använd det i stället för att gissa.

## Var datan finns
- **Inbyggt i denna fil:** arbetssätt, snabbindex till boken, kursens konventioner, och de mest använda
  tabellerna: reduktionsschema för Haigh, q, K_d, K_r, K_t för axlar (ansats/spår i drag, böj, vrid) och
  materialtabell 33.1.
- **Fullständig kunskapsbas (alla 32 foton):** filen `references/kunskapsbas.md` i denna skill-mapp. Där finns ALLA formler med ekvationsnummer
  (kap 1–3, 6, 7, 17, 23, 30), alla geometrifunktioner f₁–f₁₅ för sprickor (formler + digitaliserade tabeller),
  K_t för plattstavar (Tabell 32.1–32.3), tvärhål/kilspår/hål (32.7–32.8), Neuber (32.9),
  brottseghetsdata K_Ic och Paris-konstanter (Tabell 33.6). Läs den när snabbindex pekar på något som inte
  är inbyggt här. Om filen inte finns: säg det och be användaren läsa av sidan i boken.

## Arbetssätt när du löser en uppgift
1. Identifiera vad som behövs (formel, K_t-diagram, q, K_d, K_r, λ, geometrifunktion f, materialdata).
2. Slå upp i snabbindex → använd inbyggd tabell eller läs kunskapsbasen.
3. **Ange alltid källan**: "Handboken s. 371, Tabell 32.4" eller "ekv. (7.30)". Använd bokens
   ekvationsnummer (användaren slår upp dem).
4. **Avläsning ur digitaliserade grafer:**
   - Interpolera linjärt i x mellan tabellpunkter; vid logaritmisk x-axel (q mot ρ, 1/K_r mot R_a) interpolera i log(x).
   - Mellan kurvparametrar (R_m, D/d …) interpolera linjärt i parametern och säg att det är interpolerat.
   - Digitaliseringen är gjord från snedfotade sidor. Osäkerhet anges per tabell (typiskt ±0,01–0,02, större i
     branta delar). **Säg osäkerheten**, och när svaret ska in i Möbius (snäv tolerans): be användaren kontrollera
     avläsningen i boken (ange sida, figur och koordinater).
   - Där boken ger en formel för kurvan (många f(a/W) i kap 23) – räkna med formeln, den är exakt.
5. Det som saknas (se "Kända luckor") – säg det rakt ut, hitta inte på värden.
6. Enheter: K_Ic i MPa√m ⇒ a i **meter**. Tabellintervall (t.ex. R_m 590–690): dimensionera med **lägsta** värdet.
7. Svar till Möbius: punkt som decimaltecken och ≥ 8 värdesiffror (avrundning har kostat poäng tidigare).

## Kursens konventioner 
- Momentjämvikt: **medurs positivt**. Skriv *medurs/moturs*.
- Positivt snitt (normal +x, högra ytan på vänstra delen): **M medurs, T uppåt**; negativt snitt motsatt.
  ⇒ positivt M = drag på ovansidan, dM/dx = T.
- Rättningsmall per uppgift 6/5/4/3/0: 6 rätt; 5 rätt metod + mindre slarvfel; 4 mindre principfel
  (tecken/riktning/enhet/geometri); 3 flera mindre fel eller avgränsad deluppgift helt rätt; 0 grovt principfel
  (fel jämvikt, dimensionsfel, löst annan uppgift).
- DS-bonus: 0–3 rätt 0, 4–5 → 0,5, 6–7 → 1, 8–10 → 1,5.
- Formelsamlingsreferenser i övningarna: FS 7.27/7.30 Lamé, 7.31 ångpanneformlerna (σ_φ = pa/h, σ_z = pa/2h,
  σ_r ≈ 0); tunnväggigt rör I = πa³h, K = 2πa³h, W_v = 2πa²h; G = E/(2(1+ν)); huvudriktning
  tan2θ = 2τ_xy/(σ_x − σ_y) (i Mohrs cirkel: centrum fast, punkten flyttas, radien räknas om).

## Snabbindex (ämne → bok s. → nyckel → foto i kunskapsbasen)

| Ämne | Bok s. | Nyckel | Foto |
|---|---|---|---|
| 2D-spänning, Mohrs cirkel, huvudspänningar, τ_max | 6–9 | (1.15)–(1.21), fig 1.5–1.7 | 01–02 |
| Jämviktsekvationer kart./cyl./sfär. | 8–9 | (1.22)–(1.27) | 02 |
| Töjningskomponenter, töjningsmatris | 14–15 | (2.3)–(2.8) | 03 |
| Mohrs töjningscirkel, kompatibilitet | 18–19 | (2.21)–(2.25) | 04 |
| Hookes lag 3D, G, plan spänning/deformation | 22–23 | (3.1)–(3.11) | 05 |
| von Mises, Tresca, effektivspänning, flytlag | 28–29 | (3.30)–(3.39), fig 3.1 | 06 |
| Vridning cirk. tvärsnitt: K, W_v, τ = Gϑr | 75 | (6.72)–(6.79) | 07 |
| Tunnväggigt rör i vridning; idealplastiskt M_vs, M_vf | 76 | (6.80)–(6.86), fig 6.12 | 08 |
| Linjelast i skiva, cirkulära skivor, tjockväggiga rör | 92–93 | (7.22)–(7.29) | 09 |
| **Lamé, ångpanneformlerna, värmespänningar, krympförband** | 94–95 | (7.30)–(7.37) | 10 |
| Knäckning: Eulers fall, l_f, BSK 94 | 198–199 | Tabell 17.3, (17.10)–(17.14) | 11 |
| Spricksspetsfält, K_I/K_II/K_III | 244–245 | (23.8)–(23.13) | 12 |
| f₁, f₂ central spricka i strimla | 266–267 | – | 13 |
| f₃ spricka från hål, f₄ dubbla kantsprickor | 268–269 | | 14 |
| f₅ kantspricka drag, f₆ kantspricka böj | 270–271 | | 15 |
| f₇ ytspricka, f₈ inbäddad elliptisk spricka | 272–273 | | 16 |
| f₉ anvisad cylinderstav, f₁₀ CT-prov | 274–275 | | 17 |
| f₁₁ SEN(B), DCB | 276–277 | | 18 |
| f₁₃ platta i böj, f₁₄ cylinder med längsspricka | 278–279 | | 19 |
| f₁₅ sfär med ekvatorspricka | 280 | | 20 |
| **Reduktionsschema Haigh, säkerhet n** | 295 | 25.3.2.2–3 | 21 (inbyggt) |
| **Neuberkonstant A, kälkänslighet q** | 298 | Fig 25.8, 25.9 | 22 (inbyggt) |
| **Volymfaktor K_d** | 300 | Fig 25.10, (25.10) | 23 (inbyggt) |
| **Ytfaktor K_r** | 301 | Fig 25.11, 25.12 | 24 (inbyggt) |
| Steiners sats | 338 | (30.4)–(30.5) | 25 |
| K_t plattstavar: ansats/U-spår drag & böj | 368–369 | Tabell 32.1–32.2 | 26 |
| K_t plattor med hål (drag, böj) | 370 | Tabell 32.3 | 27 |
| **K_t axel med ansats drag/böj** | 371 | Tabell 32.4 | 27 (inbyggt) |
| **K_t axel ansats vrid; axel med spår drag/böj/vrid** | 372–373 | Tabell 32.5–32.6 | 28 (inbyggt) |
| K_t tvärhål, kilspår; cirk./elliptiska/sfäriska hål | 374–375 | Tabell 32.7–32.8 | 29 |
| K_t enligt Neuber (kälformer) | 377 | Tabell 32.9 | 30 |
| **Materialtabell stål** | 386–387 | Tabell 33.1 | 31 (inbyggt) |
| Brottseghet K_Ic, spricktillväxt (C, n) | 402–403 | Tabell 33.6 | 32 |

## Kända luckor (finns INTE i fotona – säg det, gissa inte)
- Diagrammet för **teknologisk storleksfaktor λ** saknas (reduktionsschemat s. 295 hänvisar dit; ej gjutet ⇒ λ = 1).
- **Tabell 32.10** (Neubers nomogram) saknas.
- s. 74, 294, 299, 376 bara fragment; s. 281 ej fotad.
- Elementarfall för balkböjning och vridning av icke-cirkulära tvärsnitt finns inte – använd standardformler och
  säg att de inte kommer från de fotade sidorna.
- Noterade möjliga tryckfel: (1.24) ∂σ_φϑ ≈ τ_φϑ; s. 92 "P cos π" ≈ "P cos θ"; f₆ exponent 3 (Tada har 4).

---

# INBYGGD KÄRNDATA

## s. 295 – 25.3.2.2 Reduktionsschema för Haighdiagrammet

| Ämnesstorlek | Anvisningsverkan och storleksberoende | Ytbeskaffenhet |
|---|---|---|
| Gjuten produkt: λ ur diagram för teknologisk dimensionsfaktor (saknas här). Annars λ = 1 | **Anvisning finns (K_t ≠ 1):** K_f = 1 + q(K_t − 1); storleksberoendet ingår via q ⇒ **K_d = 1**. "Se kommentar om drag-tryck s. 293." | K_r ur diagram (fig 25.11/25.12) |
| (samma) | **Anvisning saknas** (lokal spänning t.ex. FEM): K_f = 1. Drag: K_d enligt Weibull, utelämnas vanligen vid måttlig storlek. **Böj/vrid:** K_d ur fig 25.10 (Kuhn & Hardrath). | (samma) |

Total reduktion med faktorn **λ/(K_f K_d K_r)** vid konstant σ_m: (σ_m, σ_a) → (σ_m, σ_a·λ/(K_f K_d K_r)).
Fragment s. 294: τ_uv ≈ 0,6·σ_ur.

**25.3.2.3 Säkerhet mot utmattning:** arbetspunkten (lokala σ_m, σ_a) läggs in i reducerat diagram (50 % brottsannolikhet).
Om σ_m + σ_a > R_p0,2: fiktiv arbetspunkt med σ_m = R_p0,2 − σ_a (gynnsamma egenspänningar).
Säkerhet = last som ger utmattning / aktuell last (punkter i fig 25.6c, O = origo, A = arbetspunkt):
n_a = B''A/BA (σ_a ökar, σ_m konstant); n_m = A'''O/AO (σ_m ökar, σ_a konstant); n_R = B'O/BO (proportionell ökning).

## s. 298 – Fig 25.8 Neuberkonstant √A för stål (±0,01)
q = 1/(1 + √(A/ρ)) (Neuber; fig 25.9 stämmer inom ±0,035).

| R_m [MPa] | 400 | 450 | 500 | 550 | 600 | 700 | 800 | 900 | 1000 | 1200 | 1400 | 1600 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| √A [mm^½] | 0,574 | 0,495 | 0,436 | 0,396 | 0,365 | 0,310 | 0,262 | 0,217 | 0,176 | 0,122 | 0,082 | 0,046 |

## s. 298 – Fig 25.9 Kälkänslighet q för stål (x = ρ i mm, logaritmisk; ±0,01–0,015)

| ρ [mm] | R_m=400 | 700 | 1000 | 1300 | 1600 |
|---|---|---|---|---|---|
| 0,05 | 0,28 | 0,405 | 0,52 | 0,645 | 0,82 |
| 0,1 | 0,373 | 0,498 | 0,601 | 0,725 | 0,866 |
| 0,2 | 0,459 | 0,583 | 0,681 | 0,790 | 0,902 |
| 0,3 | 0,508 | 0,630 | 0,724 | 0,822 | 0,919 |
| 0,5 | 0,571 | 0,686 | 0,772 | 0,857 | 0,937 |
| 0,7 | 0,612 | 0,721 | 0,800 | 0,877 | 0,946 |
| 1 | 0,654 | 0,756 | 0,827 | 0,896 | 0,955 |
| 1,5 | 0,699 | 0,793 | 0,855 | 0,915 | 0,964 |
| 2 | 0,729 | 0,816 | 0,872 | 0,927 | 0,969 |
| 3 | 0,767 | 0,846 | 0,894 | 0,941 | 0,976 |
| 4 | 0,790 | 0,864 | 0,907 | 0,948 | 0,979 |
| 5 | 0,807 | 0,877 | 0,916 | 0,953 | 0,982 |
| 7 | 0,830 | 0,892 | 0,928 | 0,958 | 0,984 |
| 10 | 0,853 | 0,905 | 0,936 | 0,960 | 0,984 |

## s. 300 – Fig 25.10 Geometrisk volymfaktor 1/K_d, böj- och vridlast (±0,005 vid d ≥ 25 mm)

| d [mm] | Stål 1500 | 1000 | 600 | 400 | Al-leg. |
|---|---|---|---|---|---|
| ≤8 | 1,00 | 1,00 | 1,00 | 1,00 | 1,00 |
| 10 | 1,00 | 0,997 | 0,99 | 0,987 | 0,984 |
| 15 | 0,996 | 0,988 | 0,972 | 0,962 | 0,952 |
| 20 | 0,993 | 0,982 | 0,956 | 0,946 | 0,93 |
| 25 | 0,991 | 0,977 | 0,949 | 0,932 | 0,912 |
| 30 | 0,989 | 0,973 | 0,941 | 0,920 | 0,899 |
| 40 | 0,986 | 0,967 | 0,931 | 0,901 | 0,880 |
| 50 | 0,983 | 0,963 | 0,923 | 0,890 | 0,868 |
| 60 | 0,982 | 0,960 | 0,916 | 0,881 | 0,859 |
| 80 | 0,980 | 0,953 | 0,907 | 0,869 | 0,848 |
| 100 | 0,979 | 0,951 | 0,900 | 0,861 | 0,838 |
| 120 | 0,978 | 0,947 | 0,892 | 0,855 | 0,831 |
| ∞ | 0,97 | 0,93 | 0,86 | 0,80 | 0,755 |

(25.10) R_a = R_t/4 (medelytavvikelse vs profildjup).

## s. 301 – Fig 25.11 Ytfaktor 1/K_r, obearbetad yta (Lehr) (±0,01)

| R_m [MPa] | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 1000 | 1200 | 1500 |
|---|---|---|---|---|---|---|---|---|---|---|
| valshud | 0,774 | 0,710 | 0,651 | 0,596 | 0,546 | 0,501 | 0,459 | 0,421 | 0,357 | 0,287 |
| obearbetad smidd yta | 0,659 | 0,597 | 0,541 | 0,491 | 0,445 | 0,404 | 0,368 | 0,337 | 0,287 | 0,240 |

## s. 301 – Fig 25.12 Ytfaktor 1/K_r, bearbetad yta (x = R_a i µm, logaritmisk; ±0,01–0,015)

| R_a [µm] | 400 | 500 | 600 | 700 | 800 | 900 | 1000 | 1100 |
|---|---|---|---|---|---|---|---|---|
| 0,25 | 1,00 | 0,99 | 0,99 | 0,983 | 0,971 | 0,95 | 0,939 | 0,926 |
| 0,6 | 1,00 | 0,989 | 0,979 | 0,954 | 0,935 | 0,915 | 0,897 | 0,878 |
| 1 | 0,99 | 0,983 | 0,965 | 0,936 | 0,909 | 0,884 | 0,862 | 0,844 |
| 1,6 | 0,990 | 0,972 | 0,947 | 0,914 | 0,879 | 0,850 | 0,825 | 0,807 |
| 2,5 | 0,985 | 0,960 | 0,927 | 0,890 | 0,846 | 0,814 | 0,787 | 0,770 |
| 4 | 0,977 | 0,944 | 0,900 | 0,858 | 0,807 | 0,774 | 0,745 | 0,728 |
| 6 | 0,968 | 0,927 | 0,873 | 0,826 | 0,772 | 0,736 | 0,706 | 0,689 |
| 10 | 0,951 | 0,897 | 0,832 | 0,780 | 0,723 | 0,685 | 0,654 | 0,636 |
| 16 | 0,926 | 0,859 | 0,787 | 0,731 | 0,673 | 0,632 | 0,601 | 0,580 |
| 25 | 0,893 | 0,814 | 0,738 | 0,679 | 0,620 | 0,577 | 0,544 | 0,519 |
| 40 | 0,845 | 0,757 | 0,679 | 0,619 | 0,558 | 0,511 | 0,475 | 0,446 |
| 60 | 0,796 | 0,700 | 0,624 | 0,562 | 0,498 | 0,450 | 0,409 | 0,377 |
| 100 | 0,722 | 0,620 | 0,548 | 0,483 | 0,419 | 0,367 | 0,325 | 0,289 |
| 160 | 0,643 | 0,542 | 0,473 | 0,403 | 0,350 | 0,294 | 0,258 | 0,223 |

## s. 371 – Tabell 32.4 Axel med ansats, DRAG. σ_nom = 4P/(πd²). (±0,02; ±0,04 vid ρ/d ≤ 0,04)
Kurvorna börjar vid ρ/d ≈ 0,02–0,05; slutar vid 0,28.

| ρ/d | D/d=1,01 | 1,02 | 1,05 | 1,10 | 1,20 | 1,30 | 1,50 | 2,00 |
|---|---|---|---|---|---|---|---|---|
| 0,03 | 1,49 | 1,67 | 1,95 | 2,12 | – | – | – | – |
| 0,04 | 1,42 | 1,58 | 1,81 | 1,96 | 2,26 | 2,41 | 2,55 | – |
| 0,05 | 1,36 | 1,50 | 1,70 | 1,85 | 2,09 | 2,21 | 2,37 | 2,57 |
| 0,06 | 1,32 | 1,45 | 1,62 | 1,77 | 1,96 | 2,07 | 2,21 | 2,38 |
| 0,08 | 1,27 | 1,37 | 1,52 | 1,64 | 1,79 | 1,89 | 2,02 | 2,13 |
| 0,10 | 1,23 | 1,32 | 1,46 | 1,56 | 1,68 | 1,77 | 1,88 | 1,99 |
| 0,12 | 1,21 | 1,29 | 1,41 | 1,50 | 1,60 | 1,68 | 1,78 | 1,89 |
| 0,14 | 1,19 | 1,26 | 1,37 | 1,45 | 1,55 | 1,61 | 1,70 | 1,81 |
| 0,16 | 1,17 | 1,24 | 1,34 | 1,41 | 1,50 | 1,57 | 1,65 | 1,74 |
| 0,18 | 1,16 | 1,23 | 1,32 | 1,39 | 1,46 | 1,53 | 1,60 | 1,69 |
| 0,20 | 1,14 | 1,21 | 1,30 | 1,36 | 1,44 | 1,50 | 1,57 | 1,64 |
| 0,22 | 1,14 | 1,20 | 1,30 | 1,35 | 1,41 | 1,47 | 1,53 | 1,61 |
| 0,24 | 1,13 | 1,20 | 1,29 | 1,33 | 1,40 | 1,46 | 1,51 | 1,58 |
| 0,26 | 1,13 | 1,20 | 1,28 | 1,32 | 1,38 | 1,44 | 1,50 | 1,55 |
| 0,28 | 1,13 | 1,21 | 1,27 | 1,31 | 1,37 | 1,44 | 1,49 | 1,54 |

## s. 371 – Tabell 32.4 Axel med ansats, BÖJ. σ_nom = 32M/(πd³). (±0,02; ±0,05 vid ρ/d ≤ 0,04)

| ρ/d | D/d=1,01 | 1,02 | 1,05 | 1,20 | 2,0 | 6,0 |
|---|---|---|---|---|---|---|
| 0,01 | 2,03 | 2,20 | 2,39 | 2,49 | 2,61 | ≈2,75 |
| 0,02 | 1,84 | 2,00 | 2,20 | 2,35 | 2,49 | 2,60 |
| 0,03 | 1,71 | 1,84 | 2,04 | 2,20 | 2,36 | 2,50 |
| 0,04 | 1,62 | 1,74 | 1,90 | 2,06 | 2,24 | 2,40 |
| 0,06 | 1,50 | 1,59 | 1,71 | 1,86 | 2,03 | 2,19 |
| 0,08 | 1,41 | 1,50 | 1,61 | 1,72 | 1,86 | 2,01 |
| 0,10 | 1,36 | 1,44 | 1,54 | 1,63 | 1,74 | 1,86 |
| 0,12 | 1,31 | 1,39 | 1,48 | 1,55 | 1,65 | 1,75 |
| 0,14 | 1,27 | 1,35 | 1,43 | 1,50 | 1,58 | 1,67 |
| 0,16 | 1,24 | 1,31 | 1,40 | 1,45 | 1,52 | 1,60 |
| 0,18 | 1,22 | 1,29 | 1,36 | 1,42 | 1,48 | 1,55 |
| 0,20 | 1,20 | 1,27 | 1,34 | 1,39 | 1,44 | 1,50 |
| 0,22 | 1,19 | 1,25 | 1,32 | 1,36 | 1,42 | 1,46 |
| 0,24 | 1,18 | 1,23 | 1,30 | 1,34 | 1,38 | 1,42 |
| 0,26 | 1,17 | 1,22 | 1,28 | 1,32 | 1,36 | 1,39 |

## s. 372 – Tabell 32.5 Axel med ansats, VRID. τ_nom = 16M/(πd³). (±0,02; ±0,05 vid ρ/d ≤ 0,03)

| ρ/d | D/d=1,10 | 1,20 | 1,30 | 2,00 |
|---|---|---|---|---|
| 0,02 | 1,63 | 2,02 | 2,15 | 2,30 |
| 0,03 | 1,44 | 1,80 | 1,90 | 1,98 |
| 0,04 | 1,35 | 1,67 | 1,75 | 1,83 |
| 0,05 | 1,30 | 1,58 | 1,66 | 1,72 |
| 0,06 | 1,27 | 1,51 | 1,58 | 1,65 |
| 0,08 | 1,23 | 1,40 | 1,47 | 1,54 |
| 0,10 | 1,20 | 1,34 | 1,40 | 1,46 |
| 0,12 | 1,17 | 1,29 | 1,34 | 1,40 |
| 0,14 | 1,15 | 1,25 | 1,30 | 1,36 |
| 0,16 | 1,14 | 1,23 | 1,27 | 1,32 |
| 0,18 | 1,13 | 1,20 | 1,24 | 1,29 |
| 0,20 | 1,12 | 1,18 | 1,22 | 1,27 |
| 0,22 | 1,11 | 1,16 | 1,20 | 1,24 |
| 0,24 | 1,11 | 1,14 | 1,18 | 1,22 |

## s. 372 – Tabell 32.5 Axel med SPÅR, DRAG. σ_nom = 4P/(πd²) (d = botten-diameter). (±0,02; ±0,04 vid 0,10)
Brant del (ρ/d < 0,1): se kunskapsbasen (tabell ρ/d vid given K_t). K_t = 3,0 nås vid ρ/d ≈ 0,024/0,036/0,050/0,065 för D/d = 1,05/1,10/1,20/∞.

| ρ/d | D/d=1,01 | 1,02 | 1,05 | 1,10 | 1,20 | ∞ |
|---|---|---|---|---|---|---|
| 0,10 | 1,44 | 1,59 | 1,82 | 2,01 | 2,22 | 2,47 |
| 0,15 | 1,35 | 1,48 | 1,63 | 1,78 | 1,91 | 2,08 |
| 0,20 | 1,29 | 1,40 | 1,53 | 1,64 | 1,73 | 1,87 |
| 0,25 | 1,26 | 1,35 | 1,46 | 1,55 | 1,62 | 1,72 |
| 0,30 | 1,23 | 1,31 | 1,41 | 1,48 | 1,54 | 1,62 |
| 0,40 | 1,20 | 1,26 | 1,34 | 1,38 | 1,43 | 1,49 |
| 0,50 | 1,18 | 1,23 | 1,29 | 1,32 | 1,36 | 1,40 |
| 0,60 | 1,17 | 1,21 | 1,26 | 1,28 | 1,31 | 1,34 |

## s. 373 – Tabell 32.6 Axel med SPÅR, BÖJ. σ_nom = 32M/(πd³). (±0,02; ±0,03 vid ρ/d ≤ 0,15)

| ρ/d | D/d=1,01 | 1,02 | 1,05 | 1,20 | ∞ |
|---|---|---|---|---|---|
| 0,10 | 1,40 | 1,53 | 1,72 | 1,89 | 2,04 |
| 0,15 | 1,32 | 1,41 | 1,55 | 1,66 | 1,75 |
| 0,20 | 1,27 | 1,34 | 1,44 | 1,53 | 1,59 |
| 0,25 | 1,24 | 1,29 | 1,38 | 1,45 | 1,48 |
| 0,30 | 1,21 | 1,25 | 1,33 | 1,39 | 1,41 |
| 0,40 | 1,17 | 1,20 | 1,27 | 1,30 | 1,32 |
| 0,50 | 1,15 | 1,17 | 1,22 | 1,25 | 1,27 |
| 0,60 | 1,13 | 1,15 | 1,19 | 1,22 | 1,23 |

## s. 373 – Tabell 32.6 Axel med SPÅR, VRID. τ_nom = 16M/(πd³). (±0,02; ±0,04 vid 0,05)

| ρ/d | D/d=1,01 | 1,05 | 1,20 | ∞ |
|---|---|---|---|---|
| 0,05 | 1,29 | 1,53 | 1,73 | 1,83 |
| 0,10 | 1,20 | 1,35 | 1,45 | 1,52 |
| 0,15 | 1,16 | 1,27 | 1,33 | 1,39 |
| 0,20 | 1,13 | 1,23 | 1,27 | 1,31 |
| 0,30 | 1,10 | 1,17 | 1,20 | 1,23 |
| 0,40 | 1,08 | 1,14 | 1,16 | 1,18 |
| 0,50 | 1,07 | 1,12 | 1,13 | 1,14 |
| 0,60 | 1,07 | 1,11 | 1,12 | 1,13 |

## s. 386–387 – Tabell 33.1 Materialtabell (kolstål 1–8, legerade 9–20, gjutstål 21–23)
Notation: "±110" = amplitud vid σ_m = 0 (växlande); "110±110" = σ_m ± σ_a (pulserande 0→220).
σ_u = växlande drag/tryck, σ_up = pulserande drag, σ_ub = växlande böj, σ_ubp = pulserande böj,
τ_uv = växlande vrid, τ_uvp = pulserande vrid. E i GPa, ν. Marginalanteckning: σ_s = R_p0,2, σ_B = R_m.

| Nr | Beteckning | Tillstånd | E | ν | R_p0,2 | R_m | σ_u | σ_up | σ_ub | σ_ubp | τ_uv | τ_uvp |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 141312-00 (S235J0) | obehandlat | 206 | 0,3 | >240 | 360–460 | ±110 | 110±110 | ±170 | 150±150 | ±100 | 100±100 |
| 2 | 141330-01 (P235GH) | normaliserat | 206 | 0,3 | >220 | 360–440 | – | – | – | – | – | – |
| 3 | 141410-10 (S275J2) | obehandlat | 205 | 0,3 | >250 | 430 | ±180 | – | ±230 | – | – | – |
| 4 | 141450-1 (C22) | normaliserat | 205 | 0,3 | >250 | 430–510 | ±140 | 130±130 | ±190 | 170±170 | ±120 | 120±120 |
| 5 | 141510-00 (C35) | obehandlat | 205 | 0,3 | >320 | 510–640 | ±230 | – | – | – | – | – |
| 6 | **141550-01 (E295)** | normaliserat | 205 | 0,3 | >270 | 490–590 | ±180 | 160±160 | ±240 | 210±210 | ±140 | 140±140 |
| 7 | **141650-01 (E335)** | normaliserat | 206 | 0,3 | >310 | 590–690 | ±200 | 180±180 | ±270 | 240±240 | ±150 | 150±150 |
| 8 | 141650 (C45) | seghärdat | 206 | 0,3 | 550 | 860 | – | – | ±460 | – | – | – |
| 9 | 142090-3 (56Si7) | härdat | 205 | 0,3 | >1130 | 1270–1470 | – | – | – | – | – | – |
| 10 | Domex640XP | valsat | 206 | 0,3 | >640 | ~740 | – | 225±225 | – | – | – | – |
| 11 | 142216-04 (13CrMo4-5) | avspänningsglödgat | 206 | 0,3 | >270 | 430–560 | – | – | – | – | – | – |
| 13 | 142225-01 (25CrMo4) | normaliserat | 206 | 0,3 | >410 | 640–830 | – | – | – | – | – | – |
| 15 | 142225-03 (25CrMo4) | seghärdat | 206 | 0,3 | >490 | 690–830 | – | – | ±350 | – | – | – |
| 16 | 142225-04 (25CrMo4) | seghärdat | 206 | 0,3 | >590 | 790–930 | – | – | ±410 | – | – | – |
| 17 | 142225-05 (25CrMo4) | seghärdat | 206 | 0,3 | >690 | 880–1080 | – | – | ±460 | – | – | – |
| 18 | 142225-07 (25CrMo4) | seghärdat | 206 | 0,3 | >880 | 1080–1270 | – | – | – | – | – | – |
| 19 | AISI-H13 | härdat HRC45/52 | – | – | 1300/1550 | 1450/1850 | – | – | – | – | – | – |
| 20 | 142534-5 | härdat | 205 | 0,29 | >1180 | >1470 | – | – | ±620 | – | – | – |
| 21 | 141306-2 (GS200) | glödgat | 206 | 0,27 | >220 | >400 | ±180 | – | – | – | – | – |
| 22 | 141505 (G28Mn6) | gjutet | 211 | 0,29 | 190 | 460 | ±180 | – | ±190 | – | – | – |
| 23 | 141505-2 (G28Mn6) | glödgat | 211 | 0,29 | >250 | >490 | ±220 | – | ±240 | – | – | – |

(Rad 12, 142225-00 obehandlat, och rad 14, mjukglödgat HB < 210, saknar mekaniska data. Fler kolumner – densitet,
α, hårdhet, A₅, Z, R_eb, τ_sv – finns i kunskapsbasen.)

## Utmattning – standardgång (axel)
1. σ_nom ur lasten (minsta tvärsnittet). σ_m och σ_a separat (P(t) = P_m + P_a sinωt ⇒ amplitud = P_a direkt).
2. K_t ur Tabell 32.4–32.6 (rätt lastfall!), q ur fig 25.9 (ρ, R_m), K_f = 1 + q(K_t − 1).
3. K_d = 1 när anvisning finns (eller vid ren drag); K_r ur fig 25.11/25.12 (avläst 1/K_r); λ = 1 om ej gjutet.
4. Haigh: A = (0, σ_u), B = (σ_up, σ_up) (pulserande: medel = amplitud), C = (R_m, 0); reducera endast σ_a-led med
   λ/(K_f K_d K_r). Använd lägsta R_m i intervallet.
5. Arbetslinje: konstant σ_m ⇒ lodrät; proportionell last ⇒ rät linje genom origo med lutning σ_a/σ_m;
   fast last + varierande ⇒ linje från (σ_m,fast, 0). Säkerhet n = lastparameter vid brott / aktuell.

---

# KUNSKAPSBAS (transkriberad ur fotona, ordnad efter boksida)

## Anteckningar A — foto 01–07

### Foto 01 — bok s. 6–7: Kap 1 Spänningstillståndet i ett kontinuum; 1.5 Spänningstillstånd i 2-D

Sidhuvud: s. 6 "KAP 1 SPÄNNINGSTILLSTÅNDET I ETT KONTINUUM", s. 7 "1.5 2D-SPÄNNINGSTILLSTÅND".

**Avsnitt & rubriker**
- (slutet av 1.4, huvudspänningar/egenvärdesproblem)
- 1.5 SPÄNNINGSTILLSTÅND I 2-D
- Figur 1.5 Spänningskomponenter för Mohrs cirkel
- Figur 1.6 Mohrs cirkel och motsvarande fysiska plan

OBS om ekvationsnumrering: fotot är snett så ekvationsnumren hamnar visuellt en rad för lågt. Enligt texten ("Ekvation (1.17) och (1.18) är ekvationen för en cirkel i parameterform") är σ(φ) = (1.17) och τ(φ) = (1.18); motsvarande gäller (1.15)/(1.16) nedan.

**Formler**
- (1.15) Huvudspänningsproblemet, "eller med alternativa beteckningar":
  `(S − σE) n = 0,  |n| = 1`
  (S = spänningstensorn/-matrisen, E = enhetsmatrisen, n = enhetsnormal = huvudspänningsriktning, σ = huvudspänning)
- (1.16) Indexform: `(σ_ij − σ δ_ij) n_j = 0,  n_j n_j = 1`
- (1.17) `σ(φ) = σ_x cos²φ + σ_y sin²φ + 2 τ_xy sinφ cosφ`
- (1.18) `τ(φ) = \frac{σ_y − σ_x}{2} sin2φ + τ_xy cos2φ`
  där φ, σ(φ) och τ(φ) är definierade enligt figur 1.5.
- (1.19) Huvudspänningar och huvudriktning (2D):
  - `σ_1 = ½(σ_x + σ_y) + R`
  - `σ_2 = ½(σ_x + σ_y) − R`
  - `sin2ψ = τ_xy / R`
  - `cos2ψ = (σ_x − σ_y)/(2R)`
  - `tan2ψ = 2τ_xy / (σ_x − σ_y)`
  - där `R = [((σ_x − σ_y)/2)² + τ_xy²]^{1/2}` är radien i Mohrs cirkel (definierad i figur 1.6).
- (1.20) `[τ(φ)]_max = (σ_1 − σ_2)/2`  ("Av figuren framgår att…")

**Text/regler**
- Om en huvudspänning är noll råder *plant spänningstillstånd*. Detta kan karakteriseras av de båda från noll skilda huvudspänningarna och motsvarande huvudspänningsriktningar, eller av tre spänningskomponenter i planet som är vinkelrätt mot riktningen för den huvudspänning som är noll.
- I en obelastad punkt på en yttre begränsningsyta råder alltid plant spänningstillstånd.
- 1.5: I ett plan vinkelrätt mot en huvudspänningsriktning (som här får sammanfalla med z-riktningen) gäller (1.17)–(1.18).
- (1.17) och (1.18) är ekvationen för en cirkel given i parameterform; spänningarnas σ(φ) och τ(φ) variation med φ kan åskådliggöras grafiskt med hjälp av Mohrs spänningscirkel. Cirkelns centrum i σ-τ-planet ligger i punkten [(σ_x+σ_y)/2, 0], och punkterna (σ_x, τ_xy) och (σ_y, −τ_xy) utgör ändpunkter för en diameter hos cirkeln.
- Vinkeln mellan cirkelns radier till punkterna (σ_x, τ_xy) och (σ(φ), τ(φ)) är 2φ med **positiv riktning definierad medurs** enligt figur 1.6. I det fysiska planet (x-y-planet) definieras positiv riktning **moturs** enligt figur 1.5 och figur 1.6.

**Figurer**
- Figur 1.5: snittad triangel-element. Vänster: x-y-axlar; element med σ_x, τ_xy på vänstra (vertikala) sidan, τ_xy, σ_y på undre sidan, snittyta med normal vriden vinkeln φ från x-axeln och spänningar σ(φ) (normal) och τ(φ) (skjuv). Höger: kompletterande element med σ_y, τ_xy på övre sidan och σ_x, τ_xy på högra sidan, snittytan med σ(φ), τ(φ).
- Figur 1.6: Mohrs cirkel i (σ, τ)-planet, τ-axel uppåt, σ-axel åt höger. Punkter: (σ_x, τ_xy), (σ_y, −τ_xy) (diameter), (σ_1, 0), (σ_2, 0), (σ(φ), τ(φ)). Radie R. Vinkel 2φ mellan radien till (σ_x,τ_xy) och radien till (σ(φ),τ(φ)); vinkel 2ψ mellan radien till (σ_x,τ_xy) och σ-axeln mot (σ_1,0) (båda medurs). Avstånd på σ-axeln: ½(σ_x+σ_y) till centrum, ½(σ_x−σ_y) från centrum. Till höger fysiskt plan: x-y-axlar, huvudriktning 1 vriden ψ från x-axeln, riktning 2 vinkelrät; ett plan vridet φ.
  (Ingen kurva att digitalisera.)

### Foto 02 — bok s. 8–9: 1.5 (forts.) Mohrs cirklar 3D; 1.6 Jämviktsekvationer – rörelseekvationer

Sidhuvud: s. 8 "KAP 1 SPÄNNINGSTILLSTÅNDET I ETT KONTINUUM", s. 9 "1.6 JÄMVIKTSEKVATIONER".

**Avsnitt & rubriker**
- (forts. 1.5) Mohrs cirklar för treaxligt tillstånd
- 1.6 JÄMVIKTSEKVATIONER - RÖRELSEEKVATIONER
- 1.6.1 Kartesiska koordinater
- 1.6.2 Cylindriska koordinater
- 1.6.3 Sfäriska koordinater
- 1.6.4 Tensorform och matrisform
  - 1.6.4.1 KARTESISK TENSORFORM
  - 1.6.4.2 ALLMÄN TENSORFORM
- Figur 1.7 Mohrs cirklar för treaxligt tillstånd

**Formler**
- Huvudspänningar betecknas vanligen `σ_1 ≥ σ_2 ≥ σ_3` (utan nummer).
- (1.21) Maximal skjuvspänning i en given punkt: `τ_max = ½(σ_1 − σ_3)`
- (1.22) Rörelseekvationer, kartesiska koordinater:
  - `∂σ_x/∂x + ∂τ_yx/∂y + ∂τ_zx/∂z + K_x = ρ ∂²u_x/∂t²`
  - `∂τ_xy/∂x + ∂σ_y/∂y + ∂τ_zy/∂z + K_y = ρ ∂²u_y/∂t²`
  - `∂τ_xz/∂x + ∂τ_yz/∂y + ∂σ_z/∂z + K_z = ρ ∂²u_z/∂t²`
  - K_x, K_y, K_z = komponenter av vektorn för yttre kraft per volymsenhet; u_x, u_y, u_z = förskjutningar; ρ = densitet. För statiska problem är tröghetstermerna noll.
- (1.23) Jämviktsekvationer, cylindriska koordinater (r, φ, z), volymkraft K_r, K_φ, K_z:
  - `∂σ_r/∂r + (1/r) ∂τ_rφ/∂φ + ∂τ_zr/∂z + (σ_r − σ_φ)/r + K_r = 0`
  - `∂τ_rφ/∂r + (1/r) ∂σ_φ/∂φ + ∂τ_φz/∂z + 2τ_rφ/r + K_φ = 0`
  - `∂τ_zr/∂r + (1/r) ∂τ_φz/∂φ + ∂σ_z/∂z + τ_zr/r + K_z = 0`
- (1.24) Jämviktsekvationer, sfäriska koordinater (r, ϑ, φ), volymkraft K_r, K_ϑ, K_φ:
  - `∂σ_r/∂r + (1/r) ∂τ_ϑr/∂ϑ + (1/(r sinϑ)) ∂τ_rφ/∂φ + (1/r)(2σ_r − σ_ϑ − σ_φ + τ_ϑr cotϑ) + K_r = 0`
  - `∂τ_rφ/∂r + (1/r) ∂σ_φϑ/∂ϑ + (1/(r sinϑ)) ∂σ_φ/∂φ + (1/r)(3τ_rφ + 2τ_φϑ cotϑ) + K_φ = 0`  (OBS: tryckt "∂σ_φϑ" — avses sannolikt skjuvspänningen τ_φϑ)
  - `∂τ_ϑr/∂r + (1/r) ∂σ_ϑ/∂ϑ + (1/(r sinϑ)) ∂τ_φϑ/∂φ + (1/r)((σ_ϑ − σ_φ) cotϑ + 3τ_ϑr) + K_ϑ = 0`
- (1.25) Kartesisk tensorform (rörelseekvationerna (1.22) och (1.2)):
  `∂σ_ij/∂x_i + K_j = ρ ü_j`,  ekvivalent  `σ_ij,i + K_j = ρ ü_j`
- (1.26) `σ_ij = σ_ji` (symmetri)
  I (1.25) används *summationskonventionen* och i den andra ekvationen *deriveringskonventionen* (behandlas i referenslitteraturen).
- (1.27) Allmän tensorform: `σ^{ij}|_i + K^j = 0`, där `|` betecknar *kovariant derivata* enligt allmän tensoranalys, nödvändig vid kroklinjiga koordinater.

**Text/regler**
- För varje punkt i en kropp kan tre Mohrs cirklar uppritas (figur 1.7), var och en gällande för ett plan vinkelrätt mot en av de tre huvudspänningsriktningarna.
- Spänningarna σ, τ på ett allmänt plan ligger i det skuggade området (mellan stora cirkeln σ_3–σ_1 och de två små cirklarna σ_3–σ_2 och σ_2–σ_1).

**Figurer**
- Figur 1.7 Mohrs cirklar för treaxligt tillstånd: σ-axel horisontell, τ-axel vertikal. Tre cirklar genom σ_3, σ_2, σ_1 på σ-axeln; stor cirkel σ_3–σ_1 med radie τ_max markerad; område mellan stor cirkel och två små skuggat. Ingen kurva att digitalisera.

### Foto 03 — bok s. 14–15: Kap 2 Deformationstillståndet i ett kontinuum; 2.2.3 Sfäriska koordinater, 2.3 Töjningskomponenter

Sidhuvud: s. 14 "KAP 2 DEFORMATIONSTILLSTÅNDET I ETT KONTINUUM", s. 15 "2.3 TÖJNINGSKOMPONENTER".

**Avsnitt & rubriker**
- (slutet av 2.2.2 Cylindriska koordinater, förskjutningsvektor)
- 2.2.3 Sfäriska koordinater
- 2.3 TÖJNINGSKOMPONENTER
  - 2.3.1 Kartesiska koordinater
  - 2.3.2 Cylindriska koordinater
  - 2.3.3 Sfäriska koordinater
  - 2.3.4 Töjningsmatris

**Text (överst s. 14, forts. 2.2.2)**: Enhetsvektorerna i det cylindriska koordinatsystemet (r, φ, z) betecknas e_r, e_φ, e_z. Axiell symmetri med u_φ = 0 är vanligt i tekniska tillämpningar.

**Formler**
- (2.3) Förskjutningsvektor i sfäriska koordinater: `u(r, φ, ϑ) = u_r e_r + u_φ e_φ + u_ϑ e_ϑ`
  Enhetsvektorerna i systemet (r, φ, ϑ) betecknas e_r, e_φ, e_ϑ (boken skriver av misstag "cylindriska" här). Sfärisk symmetri med u_φ = u_ϑ = 0 ger ett specialfall som förekommer i tekniska och teoretiska sammanhang.
- (2.4) Kartesiska töjningar, u = (u_x, u_y, u_z) = (u, v, w):
  - Normaltöjningar: `ε_x = ∂u_x/∂x = ∂u/∂x`, `ε_y = ∂u_y/∂y = ∂v/∂y`, `ε_z = ∂u_z/∂z = ∂w/∂z`
  - Skjuvningar: `γ_xy = ∂u_x/∂y + ∂u_y/∂x = ∂u/∂y + ∂v/∂x`,
    `γ_yz = ∂u_y/∂z + ∂u_z/∂y = ∂v/∂z + ∂w/∂y`,
    `γ_zx = ∂u_z/∂x + ∂u_x/∂z = ∂w/∂x + ∂u/∂z`
- (2.5) Cylindriska koordinater, u = (u_r, u_φ, u_z):
  - `ε_r = ∂u_r/∂r`
  - `ε_φ = (1/r) ∂u_φ/∂φ + u_r/r`
  - `ε_z = ∂u_z/∂z`
  - `γ_rφ = ∂u_φ/∂r − u_φ/r + (1/r) ∂u_r/∂φ`
  - `γ_φz = (1/r) ∂u_z/∂φ + ∂u_φ/∂z`
  - `γ_zr = ∂u_r/∂z + ∂u_z/∂r`
- (2.6) Sfäriska koordinater, u = (u_r, u_φ, u_ϑ):
  - `ε_r = ∂u_r/∂r`
  - `ε_φ = (1/(r sinϑ)) ∂u_φ/∂φ + (u_ϑ/r) cotϑ + u_r/r`
  - `ε_ϑ = (1/r) ∂u_ϑ/∂ϑ + u_r/r`
  - `γ_rφ = (1/(r sinϑ)) ∂u_r/∂φ + ∂u_φ/∂r − u_φ/r`
  - `γ_φϑ = (1/r)[∂u_φ/∂ϑ − u_φ cotϑ] + (1/(r sinϑ)) ∂u_ϑ/∂φ`
  - `γ_ϑr = ∂u_ϑ/∂r − u_ϑ/r + (1/r) ∂u_r/∂ϑ`
- (2.7) Beteckningar: `ε_xy = ε_yx = ½ γ_xy` (cykl.)  — dvs. tensorskjuvtöjning = halva ingenjörsskjuvningen.
- (2.8) Töjningsmatris (visas vara en tensor, se 2.3.5):
  `T = [[ε_x, ε_xy, ε_zx], [ε_xy, ε_y, ε_yz], [ε_zx, ε_yz, ε_z]]`

**Text/regler**
- 2.3: För fullständig beskrivning av töjningstillståndet i en punkt räcker det att specificera normaltöjningarna i tre ortogonala riktningar (t.ex. x, y, z) samt de tre skjuvningarna med avseende på motsvarande axelkors. Dessa sex storheter kallas *töjningskomponenter*.

**Figurer/tabeller**: inga.

### Foto 04 — bok s. 18–19: 2.5 Deformationer i ett plan vinkelrätt mot en huvudtöjningsriktning; 2.6 Kompatibilitet

Sidhuvud: s. 18 "KAP 2 DEFORMATIONSTILLSTÅNDET I ETT KONTINUUM", s. 19 "2.6 KOMPATIBILITET".

**Avsnitt & rubriker**
- 2.5 DEFORMATIONER I ETT PLAN, VINKELRÄTT MOT EN HUVUDTÖJNINGSRIKTNING
- 2.6 KOMPATIBILITET
  - 2.6.1 Kartesiska koordinater
- Figur 2.1 Koordinater i ett plan samt definition av γ(φ)
- Figur 2.2 Mohrs töjningscirkel

**Formler**
- (2.21) `ε(φ) = ε_x cos²φ + ε_y sin²φ + γ_xy cosφ sinφ`
- (2.22) `γ(φ) = (ε_y − ε_x) sin2φ + γ_xy cos2φ`
  där φ definieras enligt figur 2.1 (plan vinkelrätt mot huvudtöjningsriktning, sammanfaller med z).
- (2.23) Huvudtöjningar och huvudriktning:
  - `ε_1 = ½(ε_x + ε_y) + R`
  - `ε_2 = ½(ε_x + ε_y) − R`
  - `sin2χ = γ_xy/(2R)`
  - `cos2χ = (ε_x − ε_y)/(2R)`
- (2.24) `R = [((ε_x − ε_y)/2)² + (γ_xy/2)²]^{1/2}` = radien i Mohrs töjningscirkel (figur 2.2).
- (2.25) Kompatibilitetsekvationerna (kartesiska, tensortöjningar ε_xy = γ_xy/2):
  - `∂²ε_x/(∂y∂z) = ∂/∂x( −∂ε_yz/∂x + ∂ε_zx/∂y + ∂ε_xy/∂z )`
  - `∂²ε_y/(∂z∂x) = ∂/∂y( −∂ε_zx/∂y + ∂ε_xy/∂z + ∂ε_yz/∂x )`
  - `∂²ε_z/(∂x∂y) = ∂/∂z( −∂ε_xy/∂z + ∂ε_yz/∂x + ∂ε_zx/∂y )`
  - `2 ∂²ε_xy/(∂x∂y) = ∂²ε_x/∂y² + ∂²ε_y/∂x²`
  - `2 ∂²ε_yz/(∂y∂z) = ∂²ε_y/∂z² + ∂²ε_z/∂y²`
  - `2 ∂²ε_zx/(∂z∂x) = ∂²ε_z/∂x² + ∂²ε_x/∂z²`

**Text/regler**
- Storheten ε(φ) är töjningen hos ett linjeelement i φ-riktningen och γ(φ) är minskningen hos vinkeln mellan de i figur 2.1 uppritade linjerna i φ- och (φ+π/2)-riktningarna.
- Variationen av ε(φ) och γ(φ) med φ kan åskådliggöras med *Mohrs töjningscirkel*. Cirkelns centrum ligger i ε–γ/2-planet i punkten [(ε_x+ε_y)/2, 0]. Punkterna [ε_x, (γ_xy/2)] och [ε_y, −(γ_xy/2)] utgör ändpunkterna för en diameter. Vinkeln mellan radierna till [ε_x, γ_xy/2] och [ε(φ), γ(φ)/2] är 2φ med positiv riktning **medurs** (figur 2.2). I det fysiska planet (x-y) definieras positiv riktning **moturs** (figur 2.1 och 2.2b).
- Liksom för spänningstillståndet kan tre Mohrs töjningscirklar uppritas, en för varje plan vinkelrätt mot en huvudtöjningsriktning.
- 2.6.1: Eftersom de sex komponenterna i töjningstensorn kan härledas ur tre förskjutningskomponenter (ekv. (2.1), (2.11)) är deras rumsderivator ej oberoende. Mellan dem råder sex samband, *kompatibilitetsekvationerna*. Ekvationerna (2.25) är inte oberoende av varandra; man kan visa att de utgör tre oberoende samband.
- (Handskriven anteckning i marginal s. 19: "riktning 1 = φ, riktning 2 = φ+90°" — ej boktext.)

**Figurer**
- Figur 2.1: x-y-system med punkt P, linjeelement av längd 1 i φ-riktning till Q, deformerat till Q′ med längd (1+ε(φ)); vinkel π/2 − γ(φ) mellan deformerade linjer. Till vänster små skisser av element som deformeras (vinkel π/2 − γ, vinkel φ).
- Figur 2.2: Mohrs töjningscirkel, axlar ε (horisontell) och γ/2 (vertikal). Punkter (ε_x, γ_xy/2), (ε_y, −γ_xy/2), (ε(φ), γ(φ)/2), (ε_1, 0), (ε_2, 0); radie R; vinklar 2φ och 2χ; avstånd ½(ε_x+ε_y) och ½(ε_x−ε_y). Höger: fysiskt plan x-y med huvudriktningar 1 (vinkel χ från x) och 2, samt vinkel φ. Ingen kurva att digitalisera.

### Foto 05 — bok s. 22–23: Kap 3 Konstitutiva ekvationer; 3.2.2 Linjärt elastiska material (Hookes lag)

Sidhuvud: s. 22 "KAP 3 KONSTITUTIVA EKVATIONER", s. 23 "3.2 ELASTISKA MATERIAL".

**Avsnitt & rubriker**
- 3.2.2 Linjärt elastiska material
  - 3.2.2.1 ISOTROPT MATERIAL
    - Hookes lag (för linjärt termoelastiskt material)
    - Hookes lag vid plant spänningstillstånd
    - Hookes lag vid plant deformationstillstånd
    - Tensorformer för Hookes lag

**Formler**
- (3.1) Hookes generaliserade lag, flexibilitetsform, med termisk utvidgning (homogent, isotropt, linjärt elastiskt material):
  - `ε_x = (1/E)[σ_x − ν(σ_y + σ_z)] + αΔT;   γ_xy = τ_xy/G`
  - `ε_y = (1/E)[σ_y − ν(σ_z + σ_x)] + αΔT;   γ_yz = τ_yz/G`
  - `ε_z = (1/E)[σ_z − ν(σ_x + σ_y)] + αΔT;   γ_zx = τ_zx/G`
  - E = elasticitetsmodulen, ν = Poissons tal, G = skjuvmodulen, α = termisk längdutvidgningskoefficient, ΔT = temperaturökningen.
- (3.2) `G = E / (2(1 + ν))`  (inramad i boken med rosa markering)
- (3.3) Hookes lag på styvhetsform (löst ur (3.1)):
  - `σ_x = E/(1+ν) [ε_x + ν/(1−2ν) (ε_x + ε_y + ε_z)] − EαΔT/(1−2ν);   τ_xy = Gγ_xy`
  - `σ_y = E/(1+ν) [ε_y + ν/(1−2ν) (ε_x + ε_y + ε_z)] − EαΔT/(1−2ν);   τ_yz = Gγ_yz`
  - `σ_z = E/(1+ν) [ε_z + ν/(1−2ν) (ε_x + ε_y + ε_z)] − EαΔT/(1−2ν);   τ_zx = Gγ_zx`
- (3.4) Plant spänningstillstånd (σ_z = 0, τ_yz = τ_zx = 0):
  - `ε_x = (1/E)[σ_x − νσ_y] + αΔT;   γ_xy = τ_xy/G`
  - `ε_y = (1/E)[σ_y − νσ_x] + αΔT;   γ_yz = 0`
  - `ε_z = −(ν/E)[σ_x + σ_y] + αΔT;   γ_zx = 0`
- (3.5) Plan spänning löst med avseende på spänningarna:
  - `σ_x = E/(1−ν²) [ε_x + νε_y] − EαΔT/(1−ν);   τ_xy = Gγ_xy`
  - `σ_y = E/(1−ν²) [ε_y + νε_x] − EαΔT/(1−ν);   τ_yz = 0`
  - `σ_z = 0;   τ_zx = 0`
- (3.6) Plant deformationstillstånd (ε_z = 0, γ_yz = γ_zx = 0):
  - `ε_x = (1−ν²)/E (σ_x − ν/(1−ν) σ_y) + α(1+ν)ΔT;   γ_xy = τ_xy/G`
  - `ε_y = (1−ν²)/E (σ_y − ν/(1−ν) σ_x) + α(1+ν)ΔT;   γ_yz = 0`
  - `ε_z = 0;   γ_zx = 0`
- (3.7) Plan deformation löst med avseende på spänningarna:
  - `σ_x = E/(1+ν) [ε_x + ν/(1−2ν)(ε_x + ε_y)] − EαΔT/(1−2ν);   τ_xy = Gγ_xy`
  - `σ_y = E/(1+ν) [ε_y + ν/(1−2ν)(ε_x + ε_y)] − EαΔT/(1−2ν);   τ_yz = 0`
  - `σ_z = Eν/((1+ν)(1−2ν)) [ε_x + ε_y] − EαΔT/(1−2ν);   τ_zx = 0`
- (3.8) Tensorform: `ε_ij = (1/(2G)) (σ_ij − ν/(1+ν) σ_kk δ_ij) + δ_ij αΔT`
- (3.9) `σ_ij = 2G[ε_ij + ν/(1−2ν) ε_kk δ_ij] − 2(1+ν)/(1−2ν) G δ_ij αΔT`
- (3.10) `σ_ij = 2μ ε_ij + λ ε_kk δ_ij − (2μ + 3λ) δ_ij αΔT`  (λ, μ = Lamés konstanter, se nästa sida)
- (3.11) [numret delvis skymt av lapp, "(3.1…"] `ε_kk = σ_kk/(3K) + 3αΔT`  — volymändring (K = kompressionsmodul, se nästa sida)

**Text/regler**
- I de fall då Hookes lag gäller sammanfaller huvudspänningsriktningarna med huvudtöjningsriktningarna.
- Plan spänning: med en huvudspänning noll. Plan deformation: med en huvudtöjning noll.
- Tensorformerna: "samt med användning av *spännings- och töjningsdeviatorer* och K enligt nästa sida" (fortsätter s. 24, ej med i fotot).

**Figurer/tabeller**: inga.

### Foto 06 — bok s. 28–29: 3.3 Plastiska material; 3.3.2.2 Fleraxligt (von Mises, Tresca); 3.3.3 Flytvillkor – flytlag

Sidhuvud: s. 28 "KAP 3 KONSTITUTIVA EKVATIONER", s. 29 "3.3 PLASTISKA MATERIAL".

**Avsnitt & rubriker**
- Figur 3.1 Flytgränskurvor för olika material (överst s. 28, slutet av 3.3.2.1)
- 3.3.2.2 FLERAXLIGT
  - von Mises flytvillkor
  - Trescas flytvillkor
- 3.3.3 Flytvillkor – flytlag, initiellt isotropt material
  - 3.3.3.1 FLYTFUNKTION, FLYTPOTENTIAL OCH HÅRDNANDEPARAMETRAR (Flytfunktion; Flytpotential; Hårdnandeparametrar)
  - 3.3.3.2 ASSOCIERAD – ICKEASSOCIERAD FLYTLAG

**Formler**
- Energirelation (onumrerad i löptext): `σ_e dε_e^p = σ_ij dε_ij^p`
- (3.30) von Mises effektivspänning:
  `σ_e = [ (3/2) s_ij s_ij ]^{1/2} = √(3J_2)`
  `= (1/√2) [ (σ_1−σ_2)² + (σ_2−σ_3)² + (σ_1−σ_3)² ]^{1/2}`
  `= [ σ_x² + σ_y² + σ_z² − σ_xσ_y − σ_yσ_z − σ_zσ_x + 3τ_xy² + 3τ_yz² + 3τ_zx² ]^{1/2}`
  (s_ij = spänningsdeviatorn enligt avsnitt 1.7; index 1,2,3 = huvudspänningar/huvudtöjningar)
- (3.31) Effektiv plastisk töjning (von Mises):
  `ε_e^p = ∫ [ (2/3) dε_ij^p dε_ij^p ]^{1/2} = ∫ (√2/3) [ (dε_1^p − dε_2^p)² + (dε_2^p − dε_3^p)² + (dε_1^p − dε_3^p)² ]^{1/2}`
- (3.32) Tresca effektivspänning: `σ_e = max( |σ_1−σ_2|, |σ_2−σ_3|, |σ_1−σ_3| )`
- (3.33) `ε_e^p = ½ ∫ dγ_max^p`, där dγ_max^p = inkrementet av maximalt förekommande plastisk skjuvning.
  (Fotot är snett: numren hamnar visuellt en rad lågt; enligt texten är (3.33) ε_e^p-uttrycket för Tresca.)
- (3.34) Flytfunktion: `f(σ_ij − α_ij, σ_f(κ)) = 0`
  σ_ij = spänningstensorn, α_ij = flytgränsytans "kinematiska förskjutning" i spänningsrymden, κ = hårdnandeparameter.
- (3.35) Flytlag via plastisk potential g(σ_ij − α_ij, σ_f(κ)): `dε_ij^p = (∂g/∂σ_ij) dλ`, där dλ ≥ 0 om f = 0 (λ = lastparameter).
- (3.36) `κ = κ_1 = ∫ σ_ij dε_ij^p`  (arbetshårdnande)
- (3.37) `κ = κ_2 = ε_e^p`  (töjningshårdnande)
- (3.38) `dα_ij = C dε_ij^p`  (flytytans centrumförskjutning proportionell mot plastiskt töjningstillskott — Prager)
- (3.39) `dα_ij = (σ_ij − α_ij) dμ,  dμ > 0`  (proportionell mot ortsvektorn från flytytans momentancentrum — Ziegler)

**Text/regler**
- 3.3.2.2: För att förutsäga när och hur plastisk deformation sker vid fleraxligt spänningstillstånd definieras en *effektiv spänning* σ_e och en *effektiv plastisk töjning* ε_e^p; den senare är associerad till effektivspänningen genom energirelationen ovan.
- von Mises hypotes (*deviationsarbetshypotesen*).
- Den plastiska effektivtöjningen ε_e^p kan endast få positiva tillskott.
- Integrationen i (3.31) ska utsträckas över hela deformationsvägen och kan skrivas i utintegrerad form (ε_e^p funktion enbart av sluttillståndet) endast om förhållandena mellan de plastiska töjningsinkrementen dε_ij^p är konstanta under hela deformationen och denna ej reverseras.
- Trescas hypotes (*skjuvspänningshypotesen*). Ekvation (3.33) gäller endast om inga singulära punkter på flytytan berörs under deformationen.
- Flytfunktion: f < 0 elastiskt tillstånd; f > 0 ofysikaliskt. Vid inkrementell ändring: df < 0 avlastning; df = 0 pålastning eller neutral belastning.
- (3.36) och (3.37) är ekvivalenta för von Mises respektive Trescas flytvillkor förutsatt att singulära punkter inte involveras i deformationsprocessen [5].
- 3.3.3.2: Principen om *maximalt plastiskt arbete* eller *Druckers postulat* leder till villkoret att det plastiska inkrementet dε_ij^p ska vara ortogonalt mot flytytan. Detta svarar mot en *associerad flytlag* med g = f. Flytvillkor enligt von Mises och Tresca används vanligen [i] denna form. (Sista ord delvis skymda av lapp.)

**Figurer**
- Figur 3.1 Flytgränskurvor för olika material. Tre skisser, y-axel σ_f (flytgräns), x-axel ε^p (plastisk töjning). Ingen numerisk skala — endast kvalitativ:
  1. Horisontell linje på nivån σ_s (konstant flytgräns, idealplastiskt).
  2. Rät linje som startar i σ_s och stiger linjärt (linjärt hårdnande).
  3. Konkav kurva från origo-nära punkt som stiger brant och planar ut (olinjärt hårdnande); x-axeln här märkt "ε…" (index avskuret).
  Digitalisering ej meningsfull (inga skalor).

### Foto 07 — bok s. 75 (s. 74 endast fragment i vänsterkant): 6.4 Vridning av rak balk; 6.4.3 Vridning av cirkulärt tvärsnitt, elastiskt material

Sidhuvud: s. 75 "6.4 VRIDNING AV RAK BALK". Vänster sida (s. 74) är nästan helt utanför bild.

**Fragment från s. 74 (vänsterkant)**
- Rubrik slutar på "…teori" (sannolikt t.ex. "6.4.1 … teori" — [oläsligt], början av rubriken utanför bild).
- Textfragment: "…g att medföra välvning …entet eller tvärsnittet i …gens styvhet. …t x-axeln sammanfal[ler] …om förblir rak under…", längre ned "…linjärt elastiskt …nstant *vridande* …(x) är tvärsnit[t]…", "…es genom".
- Ekvationsnummer synliga: (6.68), (6.69), (6.70), (6.71) — själva formlerna är utanför bild [oläsligt].

**Avsnitt & rubriker (s. 75)**
- (forts. 6.4.2, Prandtls spänningsfunktion — allmänt tvärsnitt)
- 6.4.3 Vridning av cirkulärt tvärsnitt, elastiskt material

**Formler**
- (6.72) Prandtls spänningsfunktion Φ uppfyller Poissons differentialekvation:
  `∇²Φ(y, z) = −2Gϑ`  eller  `∂²Φ/∂y² + ∂²Φ/∂z² = −2Gϑ`
  (ϑ = vridning per längdenhet, G = skjuvmodul)
- Randvillkor: `Φ_rand = konst. = H_i` på hålrand i av hål med area A_i; ytterranden indiceras 0 med `H_0 = 0`.
- (6.73) Vridande moment: `M_v = ∫_A (τ_xz y − τ_xy z) dA = 2∫_A Φ dA + 2 Σ_i H_i A_i`
- (6.74) Skjuvkompatibilitetsvillkoret (allmänt resp. linjärt elastiskt material):
  `∮_{A_i} γ(s) ds = 2ϑ A_i`,   `∮_{A_i} τ(s) ds = 2ϑ G A_i`
  med vars hjälp randvärdena H_i kan bestämmas.
- (6.75) [numret delvis skymt av lapp] För stång med konstant last: `Θ = ϑL = M_v L / (GK)`  (Θ = total vridvinkel, L = längd)
- (6.76) [numret delvis skymt] `τ_max = M_v / W_v`
  K = *vridstyvhetens tvärsnittsfaktor*, GK = *vridstyvheten*, W_v = *vridmotståndet* för tvärsnittet. Dessa storheter finns tabellerade i kapitel 30 och nedan.
  Fotnot 1: Jämför med engelska: K torsion constant, GK torsional rigidity och GK/L torsional stiffness.
- 6.4.3: Tjockväggigt cirkulärt tvärsnitt, ytterdiameter D = 2b, innerdiameter d = 2a (se figur 6.12), linjärt elastiskt material:
  - (6.77) `K = (π/2)(b⁴ − a⁴) = (π/32)(D⁴ − d⁴)`
  - (6.78) `W_v = (π/(2b))(b⁴ − a⁴) = (π/(16D))(D⁴ − d⁴)`
  - (6.79) Skjuvspänningsfördelning: `τ = Gϑr = G(Θ/L) r`  (r = radiell koordinat)
- (Handskrivet längst ned, ej boktext: "G = E/(2(1+ν))".)

**Figurer/tabeller**: inga på s. 75 (hänvisning till figur 6.12 och tabeller i kapitel 30).



---

## Anteckningar B — foto 08–13

### Foto 08 — bok s. 76: Kap 6 Teknisk balkteori — 6.4.3 (forts.) tunnväggigt cirkulärt tvärsnitt, 6.4.4 Vridning av cirkulärt tvärsnitt, olinjärt material
(Endast högersidan s. 76 syns; sidhuvud "76 KAP 6 TEKNISK BALKTEORI", sidfot "Formelsamling i hållfasthetslära".)

**Avsnitt & rubriker**
- (slutet av 6.4.3, vridning av cirkulärt tvärsnitt, linjärt elastiskt)
- 6.4.4 Vridning av cirkulärt tvärsnitt, olinjärt material
- 6.4.4.1 Idealplastiskt material
- 6.4.4.2 Stationär krypning (påbörjas; fortsätter på nästa sida)

**Figur 6.12 Cylindriska axelgeometrier** — två skisser: (vänster) tjockväggigt rör med innerradie a, ytterradie b, skjuvspänning linjärt ökande med radien (pilar); (höger) tunnväggigt rör med medelradie a, tjocklek t, text "t ≪ a, τ ≈ konst." (konstant skjuvspänning över väggen).

**Formler**
- Tunnväggigt tvärsnitt, t ≪ a, a = medelradie, t = tjocklek:
  - `(6.80)  K = 2\pi a^3 t`  (vridstyvhetens tvärsnittsfaktor)
  - `(6.81)  W_v = 2\pi a^2 t`  (vridmotstånd)
  - Skjuvspänningen är approximativt konstant: `(6.82)  \tau = G\vartheta a`  (ϑ = vridning per längdenhet, G = skjuvmodul)
- 6.4.4 Olinjärt material, cirkulärt tvärsnitt med radier a (inner), b (ytter), spännings-töjningssamband:
  - `(6.83)  \gamma = (\tau/\tau_n)^n = (\Theta r/L)_{\text{kompatibilitetsvillkor}}`
    (Θ = total vridningsvinkel, L = balklängd, r = radie, τ_n, n = materialparametrar)
  - gäller `(6.84)  M_v = \tau_n (\Theta/L)^{1/n} \frac{2\pi}{3+1/n}\left(b^{3+1/n} - a^{3+1/n}\right)`
    varur Θ och därmed skjuvspänningen kan beräknas.
- 6.4.4.1 Idealplastiskt material med sträckgräns (flytgräns i skjuvning) τ_s och γ_s = τ_s/G. Samband mellan vridmoment M_v och vridningsvinkel Θ vid elastisk-plastisk deformation:
  - `(6.85)  M_v = 2\pi\tau_s\left[\frac{b^3}{3} - \frac{a^4}{4\gamma_s L}\Theta - \frac{(\gamma_s L)^3}{12}\cdot\frac{1}{\Theta^3}\right] = 2\pi\tau_s\left[\frac{b^3}{3} - \frac{a^4}{4 r_s} - \frac{r_s^3}{12}\right]`
    Det högra uttrycket i (6.85) ger även innerradien r_s för den plastiska zonen.
    (Anm.: transkriberat exakt som tryckt; termen a⁴Θ/(4γ_sL) ser dimensionsmässigt märklig ut men så står det.)
  - Momentet vid begynnande plasticering: `M_{vs} = \pi\tau_s (b^4 - a^4)/(2b)`
  - och vid genomplasticering: `M_{vf} = 2\pi\tau_s (b^3 - a^3)/3`
  - Ekv.nr (6.86) står till höger om M_vf-raden (M_vs och M_vf hör sannolikt båda till (6.86)).
- 6.4.4.2 Stationär krypning: "Enligt den elastiska analogin kan (6.83)–(6.84) tillämpas vid vridning av en balk av ett Norton-material med spännings-töjningssambandet" … (6.87) — själva ekvationen ligger på nästa sida/skymd av tumme; nr (6.87) syns i marginalen.

### Foto 09 — bok s. 92–93: Kap 7 Plana tillstånd — 7.5.2 Linjelast i oändlig skiva, 7.6 Cirkulära skivor, 7.7 Tjockväggiga rör
(Vänster sida 92 "KAP 7 PLANA TILLSTÅND", höger sida 93 "7.7 TJOCKVÄGGIGA RÖR". Tumme täcker en tom yta nederst på s. 92 – inget formelinnehåll skymt.)

**Avsnitt & rubriker**
- 7.5.2 Linjelast i oändlig skiva (s. 92)
- 7.6 Cirkulära skivor (s. 92–93)
- 7.7 Tjockväggiga rör (s. 93)

**Figur 7.2 Linjelast på 2D-helrymd** — oändlig skiva, punkt O där linjelasten P angriper (P riktad längs x-axeln, x nedåt, y åt höger). Polära koordinater r, θ (θ mätt från x-axeln); spänningskomponenter σ_r och τ_rθ markerade.

**Formler s. 92**
Spänningstillståndet i polära resp. kartesiska koordinater:
- `(7.22)`
  - `\sigma_r = \frac{1-\nu}{4\pi}\frac{P\cos\theta}{r} - \frac{P\cos\theta}{\pi r} = -\frac{(3+\nu)}{4\pi}\frac{P\cos\theta}{r}`
    (I boken står tryckfel "P cos π" i första termen; ska vara P cos θ, vilket likheten bekräftar.)
  - `\sigma_\theta = \frac{1-\nu}{4\pi}\frac{P\cos\theta}{r}`
  - `\tau_{r\theta} = \frac{1-\nu}{4\pi}\frac{P\sin\theta}{r}`
- `(7.23)`
  - `\sigma_x = \frac{P}{4\pi}\frac{\cos\theta}{r}\left[-(3+\nu) + 2(1+\nu)\sin^2\theta\right]`
  - `\sigma_y = \frac{P}{4\pi}\frac{\cos\theta}{r}\left[1-\nu - 2(1+\nu)\sin^2\theta\right]`
  - `\tau_{xy} = -\frac{P}{4\pi}\frac{\sin\theta}{r}\left[1-\nu + 2(1+\nu)\cos^2\theta\right]`

**7.6 Cirkulära skivor** — En jämntjock cirkulär skiva med innerdiameter d och ytterdiameter D roterar med konstant vinkelhastighet ω kring sin geometriska axel. Temperaturfördelningen T(r) liksom övrig last (t.ex. övertryck på ytter- och innerrand) är rotationssymmetriska. Utgångssamband vid plant spänningstillstånd (σ_z = 0):
- `(7.24)`
  - `\sigma_r = -\frac{3+\nu}{8}\rho\omega^2 r^2 + A - \frac{B}{r^2} - E\alpha\frac{I(r)}{r^2}`
  - `\sigma_\varphi = -\frac{1+3\nu}{8}\rho\omega^2 r^2 + A + \frac{B}{r^2} + E\alpha\left[\frac{I(r)}{r^2} - T(r)\right]`
  - `I(r) = \int_{d/2}^{r} r\,T(r)\,dr,\qquad \sigma_z = 0`
  (ρ = densitet, α = längdutvidgningskoefficient, E = elasticitetsmodul, ν = tvärkontraktionstal, A, B = konstanter)
- Text s. 93: Integralen I(r) är en partikulärlösningsterm och kan räknas ut med godtycklig undre gräns, dvs. som primitiv funktion. Viss fördel kan dock nås i sluttuttryckens form om undre gränsen sätts lika med inre hålradien. Konstanterna A och B bestäms av randvillkoren.
- Radiell förskjutning: `(7.25)  u(r) = r\varepsilon_\varphi = \frac{r}{E}(\sigma_\varphi - \nu\sigma_r) + \alpha r T(r)`
- För en massiv skiva utan mekanisk last blir integralen I obestämd i r = 0. l'Hospitals regel kan dock utnyttjas med följande resultat om koncentrerad värmekälla saknas i origo:
  `(7.26)  \sigma_r = \sigma_\varphi = E\alpha\left(\frac{4}{D^2}\int_0^{D/2} T r\,dr - \frac12 T(0)\right)`  (gäller i centrum r = 0)
- Sambanden (7.24) och (7.25) gäller vid plant spänningstillstånd. Lösningar för fallet plant deformationstillstånd (ε_z = 0) fås ur lösningar för plant spänningstillstånd genom byte av materialkonstanterna enligt tabell 7.1.

**7.7 Tjockväggiga rör** — Ett långt, slutet tjockväggigt rör med innerdiameter d och ytterdiameter D utsatt för rotationssymmetrisk last (t.ex. inre och/eller yttre övertryck) konstant i z-led erhåller följande spänningstillstånd vid närvaro av temperaturhöjningar:
- `(7.27)`
  - `\sigma_r = -\frac{E\alpha}{1-\nu}\frac{I(r)}{r^2} + A - \frac{B}{r^2}`
  - `\sigma_\varphi = \frac{E\alpha}{1-\nu}\left[\frac{I(r)}{r^2} - T(r)\right] + A + \frac{B}{r^2}`
  - `\sigma_z = -\frac{E\alpha}{1-\nu}T(r) + K`
- Konstanten K bestäms av normalkraften N_z i rörets längdriktning:
  `(7.28)  N_z = -\frac{2\pi E\alpha}{1-\nu}\int_{d/2}^{D/2} r\,T(r)\,dr + \frac{\pi}{4}K(D^2 - d^2)`
- Övriga konstanter A och B bestäms av randvillkoren. Radiell förskjutning:
  `(7.29)  u(r) = r\varepsilon_\varphi = \frac{r}{E}\left[\sigma_\varphi - \nu(\sigma_r + \sigma_z)\right] + r\alpha T(r)`
- Vid frånvaro av temperaturändringar sätts T(r) = 0. För öppet rör gäller N_z = 0.

### Foto 10 — bok s. 94–95: Kap 7 Plana tillstånd — 7.7.1 Lamés formler, 7.7.2 Värmespänningar, 7.7.3 Krympförband, 7.8 Utgångssamband med komplexa funktioner
(Sidhuvud s. 94 "KAP 7 PLANA TILLSTÅND", s. 95 "7.8 TJOCKVÄGGIGA RÖR" [sic, så står det i sidhuvudet]. En röd lapp skymmer högerkanten vid ekv.nr (7.38) och slutet av en textrad på s. 95.)

**Avsnitt & rubriker**
- 7.7.1 Lamés formler för tjockväggigt rör
  - Specialfallet tunnväggigt rör, Ångpanneformlerna, Tunnväggig sfär
- 7.7.2 Värmespänningar vid stationär temperatur
- 7.7.3 Krympförband
  - 7.7.3.1 Allmänt för olika material i hålaxel och nav
  - 7.7.3.2 Samma material i axel och nav
- 7.8 Utgångssamband med komplexa funktioner

**7.7.1 Lamés formler** — slutet tjockväggigt rör, inre övertryck p, innerradie a, ytterradie b, κ = d/D = 2a/2b:
- `(7.30)`
  - `\sigma_r = \frac{p a^2}{b^2-a^2}\left(1 - \frac{b^2}{r^2}\right) = p\cdot\frac{\kappa^2}{1-\kappa^2}\left(1 - \frac{b^2}{r^2}\right)`
  - `\sigma_\varphi = \frac{p a^2}{b^2-a^2}\left(1 + \frac{b^2}{r^2}\right) = p\cdot\frac{\kappa^2}{1-\kappa^2}\left(1 + \frac{b^2}{r^2}\right)`
  - `\sigma_z = p\cdot\frac{\kappa^2}{1-\kappa^2}`  (slutet rör; handskriven anteckning i boken: "öppet σ_z = 0")

**Specialfallet tunnväggigt rör, Ångpanneformlerna, Tunnväggig sfär**
- Mantel hos tunnväggig sluten cylinder, radie a, väggtjocklek h, inre övertryck p:
  `(7.31)  \sigma_\varphi = \frac{pa}{h},\quad \sigma_z = \frac{pa}{2h},\quad \sigma_r \approx 0`
- Tunnväggig sfär, radie a, väggtjocklek h, inre övertryck p:
  `(7.32)  \sigma_\varphi = \sigma_\theta = \frac{pa}{2h},\quad \sigma_r \approx 0`

**7.7.2 Värmespänningar vid stationär temperatur** — rör med radiellt symmetrisk stationär temperaturfördelning, T_i = 0 (inre yta), T_ytter positiv, skild från noll, radier a och b (a < b):
- `(7.33)  T = \frac{T_{ytter}}{\ln(b/a)}\ln\frac{r}{a}`
- Spänningarna (T_y = T_ytter):
- `(7.34)`
  - `\sigma_r = \frac{\alpha E T_y}{1-\nu}\frac12\left(\frac{1-(a/r)^2}{1-(a/b)^2} - \frac{\ln(r/a)}{\ln(b/a)}\right)`
  - `\sigma_\varphi = \frac{\alpha E T_y}{1-\nu}\frac12\left(\frac{1+(a/r)^2}{1-(a/b)^2} - \frac{1+\ln(r/a)}{\ln(b/a)}\right)`
  - `\sigma_z = \frac{\alpha E T_y}{1-\nu}\frac12\left(\frac{2}{1-(a/b)^2} - \frac{1+2\ln(r/a)}{\ln(b/a)}\right)`

**7.7.3 Krympförband**
- 7.7.3.1 Allmänt samband mellan krymptryck p och diametralt grepp Δ (olika material i hålaxel och nav):
  `(7.35)  p\,d_n\left(\frac{1}{E_n}\left(\frac{1+\kappa_n^2}{1-\kappa_n^2} + \nu_n\right) + \frac{1}{E_a}\left(\frac{1+\kappa_a^2}{1-\kappa_a^2} - \nu_a\right)\right) = \Delta`
  där diameterförhållandena för axel (a) och nav (n) är κ_a = d_a/D_a respektive κ_n = d_n/D_n (d = inner-, D = ytterdiameter; d_n = navets innerdiameter = fogdiameter). Observera att ändeffekter inte beaktas i dessa uttryck.
- 7.7.3.2 Samma material i axel och nav:
  `(7.36)  p = \frac{E\Delta}{2d_n}\,\frac{(1-\kappa_n^2)(1-\kappa_a^2)}{1-\kappa_n^2\kappa_a^2}`
  som för massiv axel (κ_a = 0) reduceras till
  `(7.37)  p = \frac{E\Delta}{2d_n}(1-\kappa_n^2)`

**7.8 Utgångssamband med komplexa funktioner** — Spänningsfunktionen Φ(x,y) uttrycks med komplexa variabeln z = x + iy, konjugatet z̄ = x − iy och analytiska komplexa funktioner f₁ och h [”och h” delvis skymt av röd lapp]:
- `(7.38)  2\Phi(z,\bar z) = \bar z f_1(z) + \overline{z f_1(z)} + h(z) + \overline{h(z)} = 2\,\mathrm{Re}[\bar z f_1(z) + h(z)]`  (ekv.nr skymt av röd lapp; endast "(7" syns — slutsats (7.38) från numreringen)
- Spännings- och förskjutningskomponenter (med g₁(z) = h′(z)):
  `(7.39)`
  - `\sigma_x + \sigma_y = \nabla^2\Phi = 4\,\mathrm{Re}(f_1'(z))`
  - `\sigma_y - \sigma_x + 2i\tau_{xy} = 2(\bar z f_1''(z) + g_1'(z))`
  - `2G(u + iv) = \kappa f_1(z) - z\overline{f_1'(z)} - \overline{g_1(z)}`
  - `\kappa = 3 - 4\nu` (PD, plant deformationstillstånd); `\kappa = (3-\nu)/(1+\nu)` (PS, plant spänningstillstånd)
- Resulterande kraft (X, Y) och moment M₀ (riktat i z-led) p.g.a. spänningarna längs en kurva AB:
  `(7.40)`
  - `X + iY = -i\left[f_1(z) + z\overline{f_1'(z)} + \overline{g_1(z)}\right]_A^B`
  - `M_0 = \mathrm{Re}\left(\left[h(z) - z g_1(z) - z\bar z f_1'(z)\right]_A^B\right)`

### Foto 11 — bok s. 198–199: Kap 17 Elastisk stabilitet — 17.4 Stabilitet hos strävor: 17.4.1 Dimensionering enligt den äldre Stålbyggnadsnorm 70, 17.4.2 Dimensionering enligt BSK 94
(Sidhuvud s. 198 "KAP 17 ELASTISK STABILITET", s. 199 "17.4 STABILITET HOS STRÄVOR". Röd lapp skymmer ekv.nr (17.13) delvis och slutet av en textrad.)

**Avsnitt & rubriker**
- 17.4.1 Dimensionering enligt den äldre Stålbyggnadsnorm 70
- 17.4.2 Dimensionering enligt BSK 94

**Text 17.4.1**: För några olika randvillkor (Eulers knäckningsfall) finnes P_k beräknad i Tabell 17.3, där l betyder strävans längd mellan A och B, och l_f kallas *fri knäcklängd*.

**Tabell 17.3 Eulers knäckningsfall** (figurrad: vertikal sträva A överst, B nederst, axiell tryckkraft P i båda ändar; streckad knäckform)

| Eulers knäckningsfall nr | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Knäckningsfigur | fri ände A upptill, inspänd B; utböjning som kvartsvåg | ledad A och B; halv sinusvåg | ledad A, inspänd B | inspänd A och B | A inspänd i vagn (förskjutbar i sidled men ej vridbar), B inspänd |
| Randvillkor vid A | fri | länklagrad | länklagrad | fast inspänd | fast inspänd i vagn |
| Randvillkor vid B | fast inspänd | länklagrad | fast inspänd | fast inspänd | fast inspänd |
| Knäckkraft P_k | π²EI/(4l²) | π²EI/l² | 2,05π²EI/l² | 4π²EI/l² | π²EI/l² |
| l_f = π√(EI/P_k) | 2 l | l | 0,70 l | 0,5 l | l |
| γ = nl = π l/l_f | 0,5π = 1,57 | π = 3,14 | 1,43π = 4,49 | 2π = 6,28 | π = 3,14 |
| l_f,rek | 2,1 l | l | 0,8 l | 0,6 l | 1,2 l |

(l_f,rek = rekommenderad fri knäcklängd enligt Stålbyggnadsnorm 70, med hänsyn till eftergivlighet vid "fasta" inspänningar.)

**Formler s. 199**
- Alternativa uttryck för P_k:
  `(17.10)  P_k = \frac{\pi^2 EI}{l_f^2} = \frac{\pi^2 EA}{\lambda^2}`
  där A är sektionsarean och λ strävans *slankhetstal*, med tröghetsradien r_i definierad av
  `(17.11)  \lambda = l_f/r_i,\qquad r_i = \sqrt{I/A}`
- Absolutvärdet av normalspänningen för P = P_k:
  `(17.12)  \sigma_k = \frac{\pi^2 E}{\lambda^2}`
- Villkor: Formlerna (17.10) för P_k och (17.12) för σ_k gäller under förutsättning att slankhetstalet λ är så stort att materialets proportionalitetsgräns är större än σ_k. I annat fall måste σ_k beräknas på annat sätt.
- Vid dimensionering väljs den tillåtna tryckpåkänningen σ_till betryggande lågt. Säkerhetsfaktorn
  `(17.13)  n_k = \frac{\sigma_k}{\sigma_{till}}`  (ekv.nr delvis skymt, "(17.1…" — (17.13) enligt numreringen)
  väljs med hänsyn till material och till konstruktionens art. För lägre slankhetstal väljs [delvis skymt] sålunda en lägre säkerhetsfaktor.
- Diagrammet i figur 17.2 är ett utdrag ur den äldre "Stålbyggnadsnorm 70" som citeras av pedagogiska skäl. Tillåten tryckspänning beror av materialets undre sträckgräns enligt den äldre SIS-normen, och slankhetstalet. Enligt "Stålbyggnadsnorm 70" skall hänsyn tas till eftergivlighet vid "fasta" inspänningar. Detta sker genom att införa empiriska värden på fria knäcklängden, l_f,rek, se Tabell 17.3.
- För balkar av aluminiumlegeringar ges motsvarande data i figur 17.3.

**17.4.2 Dimensionering enligt BSK 94**
- Enligt Boverkets handbok om stålkonstruktioner behandlas böjknäckning med hjälp av partialkoefficienter som enligt normer beaktar osäkerheter i last, utförande och material. För utförlig behandling hänvisas till BSK 94. Risk för böjvridknäckning föreligger för enkelsymmetriska, osymmetriska tvärsnitt och tvärsnitt stagade i veka riktningen. Se också avsnitt 17.8.
- Balktvärsnitt indelas i tre tvärsnittsklasser, varav den tredje avser tvärsnitt för vilka lokal buckling inträffar vid en spänning lägre än sträckgränsen. För tvärsnitt i klass 1 och 2 som ej uppvisar lokal buckling erhålls en lastkapacitet enligt
  `(17.14)  |N_{Rcd}| = \omega_c A_{gr} f_{yd}`
  där ω_c är *reduktionsfaktorn för knäckning*, A_gr *bruttoarean* och f_yd den med säkerhetsklass och osäkerheter justerade *sträckgränsen*. Vid låg risk för personskador och hög tillverkningsnoggrannhet kan sträckgränsen användas. Detaljer ges i BSK 94.

### Foto 12 — bok s. 244–245: Kap 23 Brottmekanik — 23.4 Linjärelastisk brottmekanik: asymptotiska spricksspetsfält modus I, II, III; 23.4.2 K_I, K_II och K_III för lång spricka i helrymd
(Sidhuvud s. 244 "KAP 23 BROTTMEKANIK", s. 245 "23.4 LINJ. ELAST. BROTTMEKANIK". Fältuttrycken börjar på föregående sida — ekv. (23.1)–(23.7) finns inte på detta foto. Polära koordinater r, θ kring spricksspetsen; u, v, w = förskjutningar i x, y, z. κ definieras på tidigare sida, jfr (7.39): κ = 3−4ν (plan deformation), κ = (3−ν)/(1+ν) (plan spänning).)

**Avsnitt & rubriker**
- Modus I (s. 244), Modus II (s. 244), Modus II forts (s. 245), Modus III (s. 245)
- 23.4.2 K_I, K_II och K_III för lång spricka i helrymd (s. 245)

**Modus I**
- `(23.8)`
  - `\sigma_x = \frac{K_I}{\sqrt{2\pi r}}\left(\cos\frac\theta2\left(1 - \sin\frac\theta2\sin\frac{3\theta}{2}\right)\right) + \sigma_{xx0} + O(\sqrt r)`
  - `\sigma_y = \frac{K_I}{\sqrt{2\pi r}}\left(\cos\frac\theta2\left(1 + \sin\frac\theta2\sin\frac{3\theta}{2}\right)\right) + O(\sqrt r)`
  - `\tau_{xy} = \frac{K_I}{\sqrt{2\pi r}}\left(\cos\frac\theta2\sin\frac\theta2\cos\frac{3\theta}{2}\right) + O(\sqrt r)`
  - `\tau_{zx} = \tau_{yz} = 0`
  - `\sigma_z = \nu(\sigma_x+\sigma_y)` (plan deformation); `\sigma_z = 0` (plan spänning)
  (σ_xx0 = konstant term, "T-spänning", parallell med sprickan)
- `(23.9)`
  - `u = \frac{(1+\nu)K_I}{4\pi E}\sqrt{2\pi r}\left((2\kappa-1)\cos\frac\theta2 - \cos\frac{3\theta}{2}\right) + O(r)`
  - `v = \frac{(1+\nu)K_I}{4\pi E}\sqrt{2\pi r}\left((2\kappa+1)\sin\frac\theta2 - \sin\frac{3\theta}{2}\right) + O(r)`
  - `w = 0` (plan deformation); `w = -\frac{\nu}{E}\int(\sigma_x+\sigma_y)\,dz` (plan spänning)

**Modus II**
- `(23.10)`
  - `\sigma_x = -\frac{K_{II}}{\sqrt{2\pi r}}\left(\sin\frac\theta2\left(2 + \cos\frac\theta2\cos\frac{3\theta}{2}\right)\right) + O(\sqrt r)`
  - `\sigma_y = \frac{K_{II}}{\sqrt{2\pi r}}\left(\sin\frac\theta2\cos\frac\theta2\cos\frac{3\theta}{2}\right) + O(\sqrt r)`
  - `\tau_{xy} = \frac{K_{II}}{\sqrt{2\pi r}}\left(\cos\frac\theta2\left(1 - \sin\frac\theta2\sin\frac{3\theta}{2}\right)\right) + O(\sqrt r)`
  - `\tau_{xz} = \tau_{yz} = 0`
  - `\sigma_z = \nu(\sigma_x+\sigma_y)` (plan deformation); `0` (plan spänning)
- Modus II forts: `(23.11)`
  - `u = \frac{(1+\nu)K_{II}\sqrt{2\pi r}}{4\pi E}\left((2\kappa+3)\sin\frac\theta2 + \sin\frac{3\theta}{2}\right) + O(r)`
  - `v = -\frac{(1+\nu)K_{II}\sqrt{2\pi r}}{4\pi E}\left((2\kappa-3)\cos\frac\theta2 + \cos\frac{3\theta}{2}\right) + O(r)`
  - `w = 0` (plan deformation); `w = -\frac{\nu}{E}\int(\sigma_x+\sigma_y)\,dz` (plan spänning)

**Modus III**
- `(23.12)`
  - `\tau_{xz} = -\frac{K_{III}}{\sqrt{2\pi r}}\sin\frac\theta2 + \tau_{xz0} + O(\sqrt r)`
  - `\tau_{yz} = \frac{K_{III}}{\sqrt{2\pi r}}\cos\frac\theta2 + O(\sqrt r)`
  - `\sigma_x = \sigma_y = \sigma_z = \tau_{xy} = 0`
- `(23.13)`
  - `w = \frac{2(1+\nu)K_{III}}{\pi E}\sqrt{2\pi r}\,\sin\frac\theta2 + O(r^{3/2})`
  - `u = v = 0`

**23.4.2 K_I, K_II och K_III för lång spricka i helrymd** — Spänningsintensitetsfaktorer för en spricka av längd 2a i en oändlig solid utsatt för ett homogent avlägset spänningstillstånd (σ_ij)_∞:
- `K_I = (\sigma_{yy})_\infty\sqrt{\pi a}`
- `K_{II} = (\tau_{yx})_\infty\sqrt{\pi a}`
- `K_{III} = (\tau_{yz})_\infty\sqrt{\pi a}`
(inga ekvationsnummer tryckta vid dessa tre)

**Figur [23.]4 Spänningsintensitetsfaktorer för spricka i helrymd** (figurnumrets början skymd av tumme; troligen Figur 23.4) — kub (oändlig solid) med genomgående plan spricka av längd 2a i xz-planet; avlägsna spänningar (σ_yy)_∞ (normal mot sprickplanet), (τ_yx)_∞, (τ_yz)_∞ på ovansidan; (σ_xx)_∞, (τ_xy)_∞, (τ_xz)_∞ på sidoytan.

### Foto 13 — bok s. 266–267: Kap 23 Brottmekanik — 23.10 Elementarfall: Central spricka i strimla med föreskriven randlast / föreskriven randförskjutning
(Sidhuvud s. 266 "KAP 23 BROTTMEKANIK", s. 267 "23.10 ELEMENTARFALL". Inga ekvations- eller figurnummer är tryckta på dessa sidor — elementarfallen identifieras med rubrik.)

---
**s. 266 — Central spricka i strimla med föreskriven randlast**

Figur: rektangulär strimla, bredd 2W, höjd 2h, central spricka (genomgående) av längd 2a, parallell med randerna; jämnt fördelad dragspänning σ₀ på övre och undre rand (vinkelrätt mot sprickan).

- `K_I = \sigma_0\sqrt{\pi a}\; f_1\!\left(\frac{a}{W},\frac{h}{W}\right)`
- För h = ∞ gäller
  `f_1\!\left(\frac{a}{W}\right) = \left(\sec\frac{\pi a}{2W}\right)^{1/2}\left[1 - 0{,}025\left(\frac{a}{W}\right)^2 + 0{,}06\left(\frac{a}{W}\right)^4\right]`
- Källa: M. ISIDA, Int. J. Fract. Mech. 7 (1971) p. 301

**Diagram f₁(a/W, h/W)** (s. 266)
- x-axel: a/W, 0,0 – 0,7, rutnät var 0,1 (axeltiteln under axeln skymd/avskuren, men är a/W).
- y-axel: f₁(a/W, h/W), 1,0 – 3,5 (rutnät var 0,25; etiketter 1,0/1,5/2,0/2,5/3,0/3,5; översta rutlinjen = 3,75).
- Kurvparameter h/W = 0,4; 0,5; 0,6; 0,7; 0,8; 0,9; 1,0; 1,2; ∞ (etiketter vid högra kanten; 0,4 överst/brantast, ∞ nederst). Alla kurvor startar i f₁ = 1,0 vid a/W = 0.
- **Digitalisering** (metod: perspektivkorrigering av fotot + rutnätskorrigering + automatisk kurvföljning; ∞-kurvan kontrollerad mot formeln ovan — avvikelse ≤ 0,005 för a/W ≥ 0,2, vilket bekräftar kalibreringen). Osäkerhet: ±1–2 % för a/W ≥ 0,2; vid a/W ≤ 0,1 ligger kurvorna ihop (±0,02 absolut); 0,4-kurvan vid a/W = 0,7 ±0,05 (kurvan går nästan lodrätt där).

| a/W | h/W=0,4 | 0,5 | 0,6 | 0,7 | 0,8 | 0,9 | 1,0 | 1,2 | ∞ | (∞ enl. formel) |
|---|---|---|---|---|---|---|---|---|---|---|
| 0,00 | 1,00 | 1,00 | 1,00 | 1,00 | 1,00 | 1,00 | 1,00 | 1,00 | 1,00 | 1,000 |
| 0,05 | ≈1,01 | ≈1,01 | ≈1,01 | ≈1,005 | ≈1,005 | ≈1,00 | ≈1,00 | ≈1,00 | ≈1,00 | 1,002 |
| 0,10 | 1,07 | ≈1,05 | ≈1,04 | ≈1,03 | ≈1,02 | ≈1,015 | ≈1,015 | ≈1,01 | ≈1,01 | 1,006 |
| 0,15 | 1,15 | 1,10 | 1,07 | 1,06 | 1,05 | 1,035 | 1,03 | 1,02 | 1,015 | 1,014 |
| 0,20 | 1,255 | 1,175 | 1,13 | 1,10 | 1,085 | 1,065 | 1,055 | 1,04 | 1,025 | 1,025 |
| 0,25 | 1,38 | 1,265 | 1,20 | 1,16 | 1,13 | 1,105 | 1,085 | 1,06 | 1,04 | 1,039 |
| 0,30 | 1,52 | 1,37 | 1,285 | 1,23 | 1,185 | 1,15 | 1,125 | 1,09 | 1,06 | 1,058 |
| 0,35 | 1,67 | 1,49 | 1,385 | 1,31 | 1,25 | 1,20 | 1,165 | 1,12 | 1,08 | 1,080 |
| 0,40 | 1,84 | 1,63 | 1,50 | 1,40 | 1,325 | 1,26 | 1,215 | 1,155 | 1,11 | 1,109 |
| 0,45 | 2,03 | 1,79 | 1,625 | 1,50 | 1,405 | 1,33 | 1,27 | 1,20 | 1,14 | 1,144 |
| 0,50 | 2,245 | 1,97 | 1,77 | 1,62 | 1,495 | 1,40 | 1,33 | 1,25 | 1,185 | 1,186 |
| 0,55 | 2,50 | 2,18 | 1,94 | 1,745 | 1,59 | 1,48 | 1,40 | 1,31 | 1,24 | 1,238 |
| 0,60 | 2,84 | 2,44 | 2,13 | 1,885 | 1,70 | 1,57 | 1,48 | 1,38 | 1,30 | 1,303 |
| 0,65 | 3,24 | 2,71 | 2,335 | 2,03 | 1,82 | 1,67 | 1,57 | 1,46 | 1,385 | 1,384 |
| 0,70 | ≈3,65 | 3,03 | 2,545 | 2,19 | 1,94 | 1,78 | 1,68 | 1,555 | 1,49 | 1,487 |

---
**s. 267 — Central spricka i strimla med föreskriven randförskjutning**

Figur: strimla bredd 2W, höjd 2h, central spricka 2a; övre rand förskjuts v = v₀, undre rand v = −v₀, med u = 0 på båda randerna (randerna hålls fast i sidled).

- Plan spänning: `K_I = \frac{v_0 E}{\sqrt{h}\,(1-\nu^2)}\; f_2\!\left(\frac{a}{W},\frac{h}{W}\right)`
- Plan deformation: `K_I = \frac{v_0 E}{\sqrt{h}\,(1+\nu)^2(1-2\nu)}\; g_2\!\left(\frac{a}{W},\frac{h}{W}\right)`
  (Rottecknet ser ut att bara gälla h — "√h(1−ν²)" resp. "√h(1+ν)²(1−2ν)"; tryckt så, tolkning osäker.)
- g₂(a/W, h/W) är för närvarande ej beräknad. Approximativt gäller `g_2(a/W,h/W) \approx f_2(a/W,h/W)`.
- Källa: M. ISIDA, Int. J. Fract. Mech. 7 (1971) p. 301

**Diagram f₂(a/W, h/W)** (s. 267)
- x-axel: a/W, 0,0 – 0,8, rutnät var 0,1 (kurvorna går ända ut till 0,8).
- y-axel: f₂(a/W, h/W), 0,0 – 1,0, rutnät var 0,1.
- Kurvparameter h/W (legend i rutan): 0,4; 0,5; 0,6; 0,7; 0,8; 0,9; 1,0; 1,2; 1,5; 1,8. Alla kurvor startar i 0 vid a/W = 0 och stiger brant; 0,4 stiger snabbast (överst), 1,8 långsammast (nederst). Kurvorna planar ut mot ≈1,0; för a/W ≳ 0,55 ligger de övre kurvorna i ett tätt knippe 0,97–1,00 och korsar varandra, och flera kurvor böjer av nedåt mot a/W = 0,8.
- **Digitalisering** (samma metod som ovan). Osäkerhet: ±0,01 för a/W 0,075–0,5 (±0,005 i knippet nära 1,0); ±0,03 vid a/W ≤ 0,05 (kurvorna stiger nästan lodrätt och ligger tätt); för a/W ≥ 0,55 går det inte att säkert skilja de övre kurvorna åt (se anm.).

| a/W | 0,4 | 0,5 | 0,6 | 0,7 | 0,8 | 0,9 | 1,0 | 1,2 | 1,5 | 1,8 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0,000 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0,050 | 0,49 | 0,44 | 0,40 | 0,39 | 0,375 | 0,35 | 0,335 | 0,30 | 0,27 | 0,25 |
| 0,075 | 0,73 | 0,66 | 0,61 | 0,56 | 0,525 | 0,495 | 0,465 | 0,42 | 0,37 | 0,335 |
| 0,100 | 0,84 | 0,775 | 0,715 | 0,67 | 0,625 | 0,59 | 0,56 | 0,505 | 0,45 | 0,405 |
| 0,125 | 0,925 | 0,86 | 0,80 | 0,75 | 0,705 | 0,67 | 0,635 | 0,575 | 0,51 | 0,46 |
| 0,150 | 0,97 | 0,91 | 0,855 | 0,805 | 0,76 | 0,725 | 0,69 | 0,63 | 0,56 | 0,505 |
| 0,200 | 0,995 | 0,96 | 0,915 | 0,875 | 0,835 | 0,80 | 0,765 | 0,705 | 0,63 | 0,57 |
| 0,250 | ≈1,00 | 0,99 | 0,96 | 0,925 | 0,89 | 0,86 | 0,825 | 0,77 | 0,69 | 0,63 |
| 0,300 | ≈1,00 | ≈1,00 | 0,99 | 0,965 | 0,935 | 0,905 | 0,88 | 0,825 | 0,75 | 0,69 |
| 0,350 | ≈1,00 | ≈1,00 | ≈0,995 | 0,985 | 0,96 | 0,94 | 0,915 | 0,865 | 0,795 | 0,735 |
| 0,400 | ≈1,00 | ≈1,00 | ≈1,00 | 0,99 | 0,975 | 0,96 | 0,94 | 0,90 | 0,835 | 0,775 |
| 0,450 | ≈0,995 | ≈0,995 | ≈0,995 | 0,99 | 0,985 | 0,975 | 0,96 | 0,925 | 0,87 | 0,81 |
| 0,500 | ≈0,99 | ≈0,99 | ≈0,99 | ≈0,99 | 0,985 | 0,98 | 0,97 | 0,945 | 0,90 | 0,84 |
| 0,550 | knippe 0,98–0,99 | ″ | ″ | ″ | ″ | ≈0,98 | 0,975 | 0,955 | 0,92 | 0,86 |
| 0,600 | knippe 0,98–0,99 | ″ | ″ | ″ | ″ | ″ | ≈0,98 | 0,97 | 0,94 | 0,875 |
| 0,650 | knippe 0,98–0,99 | ″ | ″ | ″ | ″ | ″ | ″ | 0,97 | 0,955 | 0,89 |
| 0,700 | knippe 0,975–0,985 | ″ | ″ | ″ | ″ | ″ | ″ | 0,965 | 0,965 | 0,89 |
| 0,750 | knippe 0,97–0,98 | ″ | ″ | ″ | ″ | ″ | ″ | 0,95 | 0,97 | 0,89 |
| 0,800 | knippe ≈0,975 (en kurva ur knippet ≈0,95) | ″ | ″ | ″ | ″ | ″ | ″ | ≈0,925 | 0,965 | 0,885 |

Anm. f₂: Vid a/W ≈ 0,70 korsar kurvan som här tolkats som h/W = 1,2 (maxvärde ≈0,97 vid a/W ≈ 0,65, sedan fallande till ≈0,925 vid 0,8) kurvan 1,5 (stiger till ≈0,97 vid a/W ≈ 0,75). Ytterligare en kurva ur det övre knippet (troligen h/W = 1,0) faller till ≈0,95 vid a/W = 0,8. Kurvan 1,8 har max ≈0,89 vid a/W ≈ 0,70–0,75. Vilken kurva som är vilken i knippet över a/W ≈ 0,55 är [oläsligt/ej säkert identifierbart] — värdena där är 0,97–1,00 för alla h/W ≤ 1,0. Kontroll av små a/W: för a ≪ W gäller ungefär f₂ ≈ √(π(a/W)/(h/W)) (oändligt lång spricka-fri strimla, σ = Ev₀/h), vilket ger samma storleksordning och ordning mellan kurvorna som avläst.



---

## Anteckningar C — foto 14–20 (Hållfasthetslärans handbok, kap 23 Brottmekanik m.m.)

Metod för digitalisering: sidorna renderades i 5000 px bredd, graferna beskars och kurvorna digitaliserades
med ett eget skript (rutnätets alla linjer lokaliserades i fotot och kompenserades för perspektiv/sidbuktning
cell för cell, därefter avlästes kurvans mörka pixlar längs varje x). Där boken anger en formel för kurvan har
formelvärdena beräknats och jämförts med avläsningen — överensstämmelsen anges.

---

### Foto 14 — bok s. 268–269: Kap 23 Brottmekanik, 23.10 Elementarfall

**Avsnitt & rubriker**
- s. 268 (sidhuvud "KAP 23 BROTTMEKANIK"): **Sprickor utgående från cirkulärt hål i oändlig skiva**
- s. 269 (sidhuvud "23.10 ELEMENTARFALL"): **Dubbla kantsprickor i strimla med föreskriven randlast**
- (Inga ekvationsnummer är utsatta på dessa sidor; funktionerna heter f₃ och f₄.)

#### s. 268 — Sprickor utgående från cirkulärt hål i oändlig skiva
Figur: oändlig skiva med cirkulärt hål med radie r (diameter 2r); två radiella sprickor med längd a vardera,
utgående från hålkanten diametralt motsatt, vinkelrätt mot lasten. Fjärrspänning σ₀ (drag) uppåt/nedåt.

Formler:
- `K_I = σ₀ √(πa) f₃(s)`
- `f₃(s) = 0,5(3 − s)[1 + 1,243(1 − s)³] ;  0 < s < 1`
- `s = a/(r + a)`

Referenser: O.L. Bowie, *J. Math. and Phys.* 35 (1956); H. Tada, P.C. Paris, G.R. Irwin, *The Stress Analysis of
Cracks Handbook*, Del Research Corp, 1973.

Kommentar: s → 0 (kort spricka) ger f₃ → 3,365 (≈ 1,122·3, dvs. kantspricka i spänningskoncentration Kt = 3);
s → 1 (lång spricka, a ≫ r) ger f₃ → 1, dvs. Griffith-spricka med halvlängd ≈ a (egen tolkning, ej bokens text).

**Graf: f₃(s) mot s**
- x-axel: s = a/(r+a), 0,0–1,0, rutnät var 0,1.
- y-axel: f₃(s), 1,0–3,4, rutnät/etiketter var 0,4 (1,0; 1,4; 1,8; 2,2; 2,6; 3,0; 3,4).
- En kurva, monotont avtagande från ≈3,36 (s=0) till 1,0 (s=1).

Digitalisering (avläst ur grafen) jämfört med formeln — avvikelse ≤ ~1 % (≈ ±0,02 i f₃):

| s | f₃ formel | f₃ avläst graf |
|---|---|---|
| 0,00 | 3,365 | ≈3,36 (start i övre vänstra hörnet) |
| 0,05 | 3,047 | 3,05 |
| 0,10 | 2,764 | 2,76 |
| 0,15 | 2,513 | 2,51 |
| 0,20 | 2,291 | 2,29 |
| 0,25 | 2,096 | 2,09 |
| 0,30 | 1,926 | 1,92 |
| 0,35 | 1,777 | 1,78 |
| 0,40 | 1,649 | 1,65 |
| 0,45 | 1,539 | 1,54 |
| 0,50 | 1,444 | 1,44 |
| 0,55 | 1,364 | 1,36 |
| 0,60 | 1,295 | 1,29 |
| 0,65 | 1,238 | 1,23 |
| 0,70 | 1,189 | 1,18 |
| 0,75 | 1,147 | 1,14 |
| 0,80 | 1,111 | 1,11 |
| 0,85 | 1,080 | 1,08 |
| 0,90 | 1,051 | 1,05 |
| 0,95 | 1,025 | ≈1,03 |
| 1,00 | 1,000 | 1,00 (slutar i nedre högra hörnet) |

Grafen är alltså en plott av formeln; använd formeln för exakta värden.

#### s. 269 — Dubbla kantsprickor i strimla med föreskriven randlast
Figur: strimla med bredd 2W och höjd 2h, två kantsprickor med längd a från vardera kanten, mitt på höjden,
belastad med jämnt fördelad dragspänning σ₀ på ändarna ("föreskriven randlast").

Formler:
- `K_I = σ₀ √(πa) f₄(a/W) ,   h/W ≥ 2`
- `f₄(a/W) = Σ_{i=0}^{6} α_i (a/W)^i / √(1 − a/W)`
- `α_i = 1,1215; −0,5699; −0,7056; 2,4748; −3,1194; 1,8945; −0,4594`  (i = 0…6)

Referens: X. Wu, A.J. Carlsson, *Weight Functions and Stress Intensity Factor Solutions*, Pergamon Press, 1991.

**Graf: f₄(a/W, h/W) mot a/W**
- x-axel: a/W, 0,0–0,8, rutnät var 0,1.
- y-axel: f₄(a/W, h/W), 1,1–1,5, etiketter var 0,1 (1,1; 1,2; 1,3; 1,4; 1,5), rutnät var 0,05.
- En kurva (gäller h/W ≥ 2). Svagt minimum ≈1,112 vid a/W ≈ 0,2–0,25, sedan brant ökning; kurvan lämnar
  grafens övre kant (1,5) vid a/W ≈ 0,77.

Digitalisering jämförd med formeln — avvikelse ≤ ~0,5 % (±0,005):

| a/W | f₄ formel | f₄ avläst graf |
|---|---|---|
| 0,00 | 1,1215 | 1,121 |
| 0,05 | 1,1199 | 1,119 |
| 0,10 | 1,1170 | 1,117 |
| 0,15 | 1,1140 | 1,113 |
| 0,20 | 1,1121 | 1,112 |
| 0,25 | 1,1121 | 1,112 |
| 0,30 | 1,1150 | 1,115 |
| 0,35 | 1,1213 | 1,121 |
| 0,40 | 1,1318 | 1,131 |
| 0,45 | 1,1474 | 1,147 |
| 0,50 | 1,1689 | 1,168 |
| 0,55 | 1,1978 | 1,198 |
| 0,60 | 1,2360 | 1,236 |
| 0,65 | 1,2862 | 1,285 |
| 0,70 | 1,3530 | 1,355 |
| 0,75 | 1,4441 | 1,443 |
| 0,80 | 1,5736 | (utanför grafen, >1,5) |

---

### Foto 15 — bok s. 270–271: Kap 23 Brottmekanik, 23.10 Elementarfall

**Avsnitt & rubriker**
- s. 270: **Kantspricka i strimla utsatt för enaxlig dragning**
- s. 271: **Kantspricka i strimla utsatt för böjning**
- (Inga ekvationsnummer utsatta; funktionerna heter f₅ och f₆.) Längst ned på s. 270 skymtar början på
  nästa stycke ("Geom…", avskuret i fotot) [oläsligt].

#### s. 270 — Kantspricka i strimla, enaxlig dragning
Figur: strimla med bredd W, en kantspricka med djup a från vänsterkanten, dragspänning σ₀ på ändarna.

- `K_I = σ₀ √(πa) f₅(a/W)`
- `f₅(a/W) = ( (2W/(πa)) tan(πa/(2W)) )^{1/2} · ( cos(πa/(2W)) )^{−1} · ( 0,752 + 2,02(a/W) + 0,37(1 − sin(πa/(2W)))³ )`

Referens: H. Tada, P.C. Paris, G.R. Irwin, *The Stress Analysis of Cracks Handbook*, Del Research Corp, 1973.

**Graf: f₅(a/W) mot a/W**
- x-axel: a/W, 0,0–0,7, rutnät var 0,1.
- y-axel: f₅(a/W), 1,0–6,0, rutnät/etiketter var 0,5.
- En kurva, från 1,12 (a/W=0) monotont växande, brant mot slutet; når ≈5,5 vid a/W ≈ 0,68 (kurvan slutar i
  övre högra delen strax under 5,5-linjen).

| a/W | f₅ formel | f₅ avläst graf |
|---|---|---|
| 0,00 | 1,122 | 1,12 |
| 0,05 | 1,147 | 1,15 |
| 0,10 | 1,196 | 1,19 |
| 0,15 | 1,268 | 1,27 |
| 0,20 | 1,367 | 1,37 |
| 0,25 | 1,494 | 1,50 |
| 0,30 | 1,655 | 1,66 |
| 0,35 | 1,856 | 1,86 |
| 0,40 | 2,108 | 2,10 |
| 0,45 | 2,424 | 2,42 |
| 0,50 | 2,827 | 2,82 |
| 0,55 | 3,349 | 3,33 |
| 0,60 | 4,043 | 4,01 |
| 0,65 | 4,999 | ≈4,9–5,0 |
| 0,70 | 6,376 | (utanför; kurvan slutar ≈5,5 vid 0,68) |

Avvikelse graf/formel ≤ ~1 % (±0,03) upp till a/W = 0,6.

#### s. 271 — Kantspricka i strimla, böjning
Figur: strimla med bredd W, kantspricka med djup a, böjmoment M i ändarna (i planet).

- `K_I = σ₀ √(πa) f₆(a/W)`
- `σ₀ = 6M/(tW²)` ,  `t = tjocklek`
- `f₆(a/W) = ( (2W/(πa)) tan(πa/(2W)) )^{1/2} · ( cos(πa/(2W)) )^{−1} · ( 0,923 + 0,199(1 − sin(πa/(2W)))³ )`
  - OBS: boken trycker exponent **3** på (1 − sin)-termen (Tadas original har exponent 4). Grafen i boken
    stämmer med exponent 3 (kontrollerat: t.ex. a/W = 0,05 → graf 1,081; exp 3 ger 1,083, exp 4 ger 1,071).
    Skillnaden är < 2 % och försvinner för a/W > 0,4.

Referenser: H. Tada, P.C. Paris, G.R. Irwin, *The Stress Analysis of Cracks Handbook*, Del Research Corp, 1973;
B. Gross, J.E. Srawley, NASA TN D-2603 (1965).

**Graf: f₆(a/W) mot a/W**
- x-axel: a/W, 0,0–0,7, rutnät var 0,1.
- y-axel: f₆(a/W), 1,0–3,0, rutnät/etiketter var 0,2.
- En kurva: 1,12 vid a/W=0, minimum ≈1,05 vid a/W ≈ 0,15–0,17, sedan brant stigande; slutar vid a/W = 0,7
  på ≈2,7–2,85 [ändpunkten osäker].

| a/W | f₆ formel (exp 3) | f₆ avläst graf |
|---|---|---|
| 0,00 | 1,122 | 1,12 |
| 0,05 | 1,083 | 1,08 |
| 0,10 | 1,060 | 1,06 |
| 0,15 | 1,051 | 1,05 |
| 0,20 | 1,057 | 1,056 |
| 0,25 | 1,078 | 1,076 |
| 0,30 | 1,115 | 1,113 |
| 0,35 | 1,170 | 1,168 |
| 0,40 | 1,245 | 1,245 |
| 0,45 | 1,347 | 1,344 |
| 0,50 | 1,481 | 1,48 |
| 0,55 | 1,659 | 1,66 |
| 0,60 | 1,901 | 1,90 |
| 0,65 | 2,235 | 2,24 |
| 0,70 | 2,717 | ≈2,7 (kurvans slut) |

Avvikelse graf/formel ≤ ~0,5 %.

---

### Foto 16 — bok s. 272–273: Kap 23 Brottmekanik, 23.10 Elementarfall

**Avsnitt & rubriker**
- s. 272: **Elliptisk ytspricka**
- s. 273: **Elliptisk inre spricka**
- (Inga ekvationsnummer utsatta; funktionerna heter f₇ och f₈.)

#### s. 272 — Elliptisk ytspricka
Figur: platta med tjocklek t under dragspänning σ₀ (vinkelrätt mot sprickplanet). Halvelliptisk ytspricka
med djup a (in i plattan) och ytlängd 2c.

- `K_Imax = σ₀ √(πa) f₇(a/c, a/t)`
- `f₇(a/c, a/t) = Q^{−1/2} [ M₁ + M₂(a/t)² + M₃(a/t)⁴ ]`
- `M₁ = 1,13 − 0,09(a/c)`
- `M₂ = −0,54 + 0,89/(0,2 + a/c)`
- `M₃ = 0,5 − 1,0/(0,65 + a/c) + 14(1 − a/c)^{24}`
- `Q = 1 + 1,464(a/c)^{1,65}`   (Q = formfaktor för ellipsen)

Referens: J.C. Newman, Jr, I.S. Raju, *Eng. Fracture Mech.* (1981) p. 185.

**Graf: f₇(a/c, a/t) mot a/t**
- x-axel: a/t, 0,0–0,8, rutnät var 0,1.
- y-axel: f₇(a/c, a/t), 0,0–4,0, rutnät/etiketter var 0,5.
- Kurvparameter a/c = 0; 0,2; 0,4; 0,6; 0,8; 1,0 (etiketter till höger, rubrik "a/c").
  Kurvan a/c = 0 stiger brant och slutar vid grafens övre kant (4,0) vid a/t ≈ 0,58.
  a/c = 0,2 stiger till ≈1,85 vid a/t = 0,8; a/c = 0,4 till ≈1,31; a/c = 0,6 ≈1,03; a/c = 0,8 ≈0,85; a/c = 1,0 ≈0,72.
  (I fotot ser kurvorna flackare ut p.g.a. kraftig perspektivsnedhet; rutnätskorrigerad avläsning stämmer med formeln.)
- Kontroll avläst graf mot formel (rutnätskorrigerad digitalisering), avvikelse ≤ ~1,5 %:
  a/t=0,01: avläst 0,656/0,742/0,838/0,942/1,057/1,123 (a/c=1,0…0); a/t=0,79: avläst 0,715/0,843/1,027/1,308/1,825
  (a/c=1,0…0,2); a/c=0: a/t=0,45 → 2,455 (formel 2,453), a/t=0,55 → 3,485 (formel 3,499).

Värdetabell f₇ (beräknad ur formeln, = grafens kurvor; grafavläsning ±1–2 %):

| a/t | a/c=0 | a/c=0,2 | a/c=0,4 | a/c=0,6 | a/c=0,8 | a/c=1,0 |
|---|---|---|---|---|---|---|
| 0,00 | 1,130 | 1,059 | 0,951 | 0,843 | 0,746 | 0,663 |
| 0,05 | 1,140 | 1,063 | 0,953 | 0,844 | 0,746 | 0,663 |
| 0,10 | 1,170 | 1,075 | 0,959 | 0,847 | 0,748 | 0,664 |
| 0,15 | 1,225 | 1,095 | 0,969 | 0,853 | 0,751 | 0,665 |
| 0,20 | 1,307 | 1,122 | 0,983 | 0,860 | 0,755 | 0,668 |
| 0,25 | 1,425 | 1,157 | 1,001 | 0,870 | 0,761 | 0,670 |
| 0,30 | 1,587 | 1,199 | 1,022 | 0,881 | 0,767 | 0,674 |
| 0,35 | 1,803 | 1,247 | 1,046 | 0,894 | 0,774 | 0,677 |
| 0,40 | 2,087 | 1,301 | 1,072 | 0,908 | 0,782 | 0,681 |
| 0,45 | 2,453 | 1,360 | 1,101 | 0,924 | 0,790 | 0,686 |
| 0,50 | 2,918 | 1,424 | 1,132 | 0,940 | 0,799 | 0,690 |
| 0,55 | 3,499 | 1,491 | 1,163 | 0,957 | 0,808 | 0,695 |
| 0,60 | (4,22, utanför grafen) | 1,561 | 1,195 | 0,974 | 0,817 | 0,700 |
| 0,65 | (5,10, utanför grafen) | 1,633 | 1,228 | 0,990 | 0,826 | 0,705 |
| 0,70 | (6,16, utanför grafen) | 1,706 | 1,259 | 1,006 | 0,834 | 0,709 |
| 0,75 | (7,43, utanför grafen) | 1,778 | 1,288 | 1,021 | 0,842 | 0,713 |
| 0,80 | (8,94, utanför grafen) | 1,848 | 1,315 | 1,033 | 0,849 | 0,717 |


#### s. 273 — Elliptisk inre spricka
Figur: platta med tjocklek t, dragspänning σ₀; inbäddad elliptisk spricka med axlar 2a (i tjockleksled) och 2c.

- `K_Imax = σ₀ √(πa) f₈(a/c, a/t)`
- `f₈(a/c, a/t) = Q^{−1/2} [ M₁ + M₂(a/t)² + M₃(a/t)⁴ ]`
- `M₁ = 1`
- `M₂ = 0,05/(0,11 + (a/c)^{3/2})`
- `M₃ = 0,29/(0,23 + (a/c)^{3/2})`
- `Q = 1 + 1,464(a/c)^{1,65}`

Referens: J.C. Newman, Jr, I.S. Raju, *Eng. Fracture Mech.* (1981) p. 185.

**Graf: f₈(a/c, a/t) mot a/t**
- x-axel: a/t, 0,0–0,8, rutnät var 0,1.
- y-axel: f₈(a/c, a/t), 0,6–1,8, rutnät/etiketter var 0,2.
- Kurvparameter a/c = 0; 0,2; 0,4; 0,6; 0,8 (ingen kurva för 1,0). Kurvan a/c = 0 når 1,8 vid a/t ≈ 0,8 (övre högra hörnet).
- Kontroll avläst graf (a/c = 0,8/0,6/0,4/0,2/0): a/t=0,25 → 0,709/0,790/0,882/0,972/1,035; a/t=0,45 → 0,723/0,812/0,918/1,039/1,146;
  a/t=0,65 → 0,761/0,870/1,015/1,206/1,417; a/t=0,75 → 0,795/0,923/1,100/1,357/1,653. Avvikelse mot formel ≤ 0,5 %.

Värdetabell f₈ (beräknad ur formeln, = grafens kurvor; a/c = 1,0 finns ej i grafen men ges av formeln):

| a/t | a/c=0 | a/c=0,2 | a/c=0,4 | a/c=0,6 | a/c=0,8 | a/c=1,0 |
|---|---|---|---|---|---|---|
| 0,00 | 1,000 | 0,952 | 0,869 | 0,783 | 0,705 | 0,637 |
| 0,05 | 1,001 | 0,953 | 0,870 | 0,783 | 0,705 | 0,637 |
| 0,10 | 1,005 | 0,955 | 0,871 | 0,784 | 0,705 | 0,637 |
| 0,15 | 1,011 | 0,958 | 0,872 | 0,785 | 0,706 | 0,638 |
| 0,20 | 1,020 | 0,963 | 0,875 | 0,786 | 0,707 | 0,638 |
| 0,25 | 1,033 | 0,971 | 0,879 | 0,789 | 0,708 | 0,639 |
| 0,30 | 1,051 | 0,981 | 0,884 | 0,792 | 0,710 | 0,641 |
| 0,35 | 1,075 | 0,994 | 0,892 | 0,796 | 0,713 | 0,643 |
| 0,40 | 1,105 | 1,013 | 0,902 | 0,802 | 0,717 | 0,645 |
| 0,45 | 1,144 | 1,036 | 0,915 | 0,810 | 0,722 | 0,649 |
| 0,50 | 1,192 | 1,066 | 0,932 | 0,821 | 0,729 | 0,654 |
| 0,55 | 1,253 | 1,104 | 0,953 | 0,834 | 0,738 | 0,659 |
| 0,60 | 1,327 | 1,150 | 0,980 | 0,850 | 0,748 | 0,667 |
| 0,65 | 1,417 | 1,207 | 1,013 | 0,870 | 0,761 | 0,676 |
| 0,70 | 1,525 | 1,277 | 1,053 | 0,895 | 0,778 | 0,687 |
| 0,75 | 1,655 | 1,360 | 1,102 | 0,925 | 0,797 | 0,701 |
| 0,80 | 1,807 (≈ grafens övre hörn 1,8) | 1,459 | 1,160 | 0,961 | 0,821 | 0,717 |

---

### Foto 17 — bok s. 274–275: Kap 23 Brottmekanik, 23.10 Elementarfall

**Avsnitt & rubriker**
- s. 274: **Anvisad cylindrisk stång.**
- s. 275: **Compact tension (CT) provstav.**
- (Inga ekvationsnummer utsatta; funktionerna heter f₉ och f₁₀.) Längst ned på s. 274 skymtar en avskuren
  textrad som börjar med "G…" [oläsligt/avskuret].

#### s. 274 — Anvisad cylindrisk stång
Figur: cylindrisk stång med ytterdiameter ⌀D och runtomgående skarp anvisning (spricka) ned till kärndiameter ⌀d;
dragkraft P i axelled.

- `σ₀ = 4P/(πD²)`   (nominell spänning på *bruttoarean*)
- `a = (D − d)/2`   (sprickdjup)
- `K_I = σ₀ √(πa) f₉(a/D)`
- `f₉(a/D) = (1 − 2a/D)^{−3/2} × ( 1,122 − 1,302(2a/D) + 0,988(2a/D)² − 0,308(2a/D)³ )`

Referenser: Bueckner, ASTM STP 381 (1965); J.P. Benthem, W.T. Koiter, Chapter 3 in *Methods of Analysis of
Crack Problems*, Noordhoff (1972).

**Graf: f₉(a/D) mot a/D**
- x-axel: a/D, 0,00–0,40, rutnät/etiketter var 0,05.
- y-axel: f₉(a/D), 1,0–5,0, rutnät/etiketter var 0,5.
- En kurva från 1,12 (a/D=0), brant stigande; lämnar grafen vid ≈4,4–4,5 strax före a/D ≈ 0,375.
- Kontroll: digitaliserad kurva stämmer med formeln inom ≈1 % (t.ex. a/D=0,125 → 1,318 avläst / 1,314 formel;
  0,225 → 1,737/1,736; 0,275 → 2,166/2,165; 0,325 → 2,92/2,94).

| a/D | f₉ formel | f₉ avläst |
|---|---|---|
| 0,000 | 1,122 | 1,12 |
| 0,025 | 1,144 | 1,144 |
| 0,050 | 1,173 | 1,17 |
| 0,075 | 1,210 | 1,211 |
| 0,100 | 1,256 | 1,26 |
| 0,125 | 1,314 | 1,318 |
| 0,150 | 1,386 | 1,39 |
| 0,175 | 1,477 | 1,480 |
| 0,200 | 1,591 | 1,60 |
| 0,225 | 1,736 | 1,737 |
| 0,250 | 1,922 | ≈1,92 |
| 0,275 | 2,165 | 2,166 |
| 0,300 | 2,490 | 2,48 |
| 0,325 | 2,939 | 2,92 |
| 0,350 | 3,585 | ≈3,5 |
| 0,375 | 4,571 | (≈4,5, kurvans slut) |
| 0,400 | 6,205 | — |

#### s. 275 — Compact tension (CT) provstav
Figur: CT-provstav, total bredd 1,25W, bredd W från bakkant till lastlinje, spricklängd a mätt från lastlinjen
(hålcentrum) till sprickspetsen; hål ⌀W/4 med centrum 0,275W från sprickplanet; halv höjd 0,6W; tjocklek t.
Last P genom hålen (öppnande).

- `K_I = P/(t W^{1/2}) · f₁₀(a/W)`
- `f₁₀(a/W) = (2 + a/W)/(1 − a/W)^{3/2} · [ 0,886 + 4,64(a/W) − 13,32(a/W)² + 14,72(a/W)³ − 5,6(a/W)⁴ ]`
- För standardprovstaven rekommenderas `t = W/2 ,  a = W/2`.

Referens: ASTM E 399, American Society for Testing and Materials.

**Graf: f₁₀(a/W) mot a/W**
- x-axel: a/W, 0,40–0,70, rutnät/etiketter var 0,05.
- y-axel: f₁₀(a/W), 6,0–22,0, rutnät/etiketter var 2,0.
- En kurva från ≈7,3 (a/W=0,40) till ≈21,5 (a/W=0,70, övre högra hörnet).
- Kontroll: avläst stämmer med formeln inom ≈0,5 % (0,44 → 8,09/8,11; 0,54 → 10,97/10,98; 0,64 → 16,15/16,12;
  0,69 → 20,54/20,45). Vid a/W = 0,5 (standard): f₁₀ = 9,66.

| a/W | f₁₀ formel | f₁₀ avläst |
|---|---|---|
| 0,400 | 7,28 | ≈7,3 |
| 0,425 | 7,78 | 7,77 |
| 0,450 | 8,34 | ≈8,34 |
| 0,475 | 8,96 | 9,01 |
| 0,500 | 9,66 | ≈9,65 |
| 0,525 | 10,45 | 10,45 |
| 0,550 | 11,36 | ≈11,36 |
| 0,575 | 12,42 | 12,41 |
| 0,600 | 13,65 | ≈13,65 |
| 0,625 | 15,11 | 15,08 |
| 0,650 | 16,86 | ≈16,9 |
| 0,675 | 18,97 | 19,16 |
| 0,700 | 21,55 | ≈21,5 |

---

### Foto 18 — bok s. 276–277: Kap 23 Brottmekanik, 23.10 Elementarfall

**Avsnitt & rubriker**
- s. 276: **Trepunkts böjprovstav (SEN(B))**
- s. 277: **Double cantilevered beam (DCB) provstav.**
- Bildtext under grafen s. 276: **"Geometrifunktion för fall 11"** (fallen i 23.10 är alltså numrerade efter
  geometrifunktionens index; de avskurna raderna "G…"/"Geom…" längst ned på s. 270 och s. 274 är sannolikt
  motsvarande bildtexter "Geometrifunktion för fall 5" resp. "… fall 9" — ej verifierat, avskuret i fotona.)

#### s. 276 — Trepunkts böjprovstav SEN(B)
Figur: balk med höjd W, tjocklek t, stödavstånd s, kantspricka med djup a mitt under lasten P (stödkrafter P/2).
För standardprovstaven rekommenderas: `s = 4W ,  t = W/2 ,  a = W/2`.

- `K_I = P s/(t W^{3/2}) · f₁₁(a/W)`
- `f₁₁(a/W) = 3(a/W)^{1/2} / [ 2(1 + 2a/W)(1 − a/W)^{3/2} ] · [ 1,99 − (a/W)(1 − a/W)(2,15 − 3,93(a/W) + 2,7(a/W)²) ]`

Referens: ASTM E 399, American Society for Testing and Materials.

**Graf: f₁₁(a/W) mot a/W ("Geometrifunktion för fall 11")**
- x-axel: a/W, 0,40–0,70, rutnät/etiketter var 0,05.
- y-axel: f₁₁(a/W), 1,5–6,0, rutnät/etiketter var 0,5.
- En kurva från ≈1,98 (a/W=0,40) till ≈5,85 (a/W=0,70, nära övre högra hörnet).
- Kontroll: avläst graf stämmer med formeln inom ≈0,5 % (0,425 → 2,124/2,126; 0,525 → 2,884/2,887;
  0,625 → 4,160/4,165; 0,675 → 5,174/5,181). Standardstaven a/W = 0,5: f₁₁ = 2,66.

| a/W | f₁₁ formel | f₁₁ avläst |
|---|---|---|
| 0,400 | 1,982 | ≈2,0 |
| 0,425 | 2,126 | 2,124 |
| 0,450 | 2,285 | ≈2,29 |
| 0,475 | 2,463 | 2,464 |
| 0,500 | 2,662 | ≈2,66 |
| 0,525 | 2,887 | 2,884 |
| 0,550 | 3,142 | ≈3,14 |
| 0,575 | 3,434 | 3,430 |
| 0,600 | 3,772 | ≈3,77 |
| 0,625 | 4,165 | 4,160 |
| 0,650 | 4,628 | ≈4,62 |
| 0,675 | 5,181 | 5,174 |
| 0,700 | 5,850 | ≈5,8 (kurvans slut) |

#### s. 277 — Double cantilevered beam (DCB) provstav
Figur: balk med höjd 2h och tjocklek t, spricka längs mittplanet med längd a (från lastangreppspunkten till
sprickspetsen); armarna dras isär med krafterna P (uppåt/nedåt); öppningsförskjutning 2v₀ vid lastpunkten.
Villkor (liten marginaltext, svårläst): `a ≫ h ,  a ≫ t`.

- Kraften föreskriven:       `K_I = 2√3 P/(t h^{1/2}) · (a/h)`
- Förskjutningen föreskriven: `K_I = √3 E v₀/(2 h^{1/2}) · (h/a)²`

(Ingen graf på s. 277; resten av sidan är tom.)

---

### Foto 19 — bok s. 278–279: Kap 23 Brottmekanik, 23.10 Elementarfall

**Avsnitt & rubriker**
- s. 278: **Platta med central genomgående spricka.** (plattböjning)
- s. 279: **Cylinder under inre övertryck med longitudinell genomgående spricka.**
- Avskurna bildtexter längst ned: s. 278 "Geometrifunkti[on för fall 13]", s. 279 "[Geometrifunktion fö]r fall 14"
  (delvis synliga). Fall 12 visas inte med graf — sannolikt DCB-provstaven på s. 277 (ej utsagt i fotot).

#### s. 278 — Platta med central genomgående spricka (böjning)
Figur: platta med tjocklek t, bredd 2W, längd 2h, genomgående central spricka med längd 2a (vinkelrätt mot
böjspänningen); kantmoment M₀ längs de korta kanterna. Text i figuren: "M₀ = moment per längdenhet".

- `K_I = σ₀ √(πa) f₁₃(a/W)`
- `σ₀ = 6M₀/t²`   (nominell böjspänning i ytan)

Referens: W.K. Wilson, D.G. Thompson, *Int. J. Eng. Fract. Mech.* 3 (1971) p. 97.

**Graf: f₁₃(a/W) mot a/W** — ingen formel ges, endast graf → helt digitaliserad.
- x-axel: a/W, 0,00–0,50, rutnät/etiketter var 0,05.
- y-axel: f₁₃(a/W), 1,00–1,16, rutnät/etiketter var 0,02.
- En kurva: startar i 1,00 (a/W=0) med horisontell tangent, långsam ökning, nästan linjär från a/W ≈ 0,25;
  slutar ≈1,155 vid a/W = 0,50 (precis under övre högra hörnet).

Digitaliserade värden (≈30 avlästa punkter, utjämnade med polynom, max residual 0,0007).
Uppskattad osäkerhet ±0,002 (±0,003 för a/W > 0,4 p.g.a. sidans krökning):

| a/W | f₁₃ |
|---|---|
| 0,000 | 1,000 |
| 0,025 | 1,001 |
| 0,050 | 1,002 |
| 0,075 | 1,003 |
| 0,100 | 1,005 |
| 0,125 | 1,008 |
| 0,150 | 1,012 |
| 0,175 | 1,017 |
| 0,200 | 1,023 |
| 0,225 | 1,031 |
| 0,250 | 1,039 |
| 0,275 | 1,048 |
| 0,300 | 1,058 |
| 0,325 | 1,069 |
| 0,350 | 1,080 |
| 0,375 | 1,092 |
| 0,400 | 1,104 |
| 0,425 | 1,116 |
| 0,450 | 1,129 |
| 0,475 | 1,142 |
| 0,500 | 1,155 |

#### s. 279 — Cylinder under inre övertryck, longitudinell genomgående spricka
Figur: tunnväggigt rör, radie r (diameter 2r), väggtjocklek t, längd L, inre övertryck p₀; axiell (longitudinell)
genomgående spricka med längd 2a.
Villkor (liten text i marginalen): `r ≫ t ,  a ≫ t ,  L ≫ r` (svårläst, men så tolkat).

- `σ₀ = p₀ r/t`   (tangentialspänning)
- `K_I = σ₀ √(πa) f₁₄(λ)`
- där `λ = a/(r t)^{1/2}`
- `f₁₄(λ) = (1 + 1,25λ²)^{1/2}` för `0 ≤ λ ≤ 1`
- `f₁₄(λ) = 0,6 + 0,9λ` för `1 ≤ λ ≤ 5`

Referenser: H. Tada, P.C. Paris, G.R. Irwin, *The Stress Analysis of Cracks Handbook*, Del Research Corp, 1973;
F. Erdogan, J.J. Kibler, *Int. J. of Fract. Mech.* 5 (1969) p. 229.

**Graf: f₁₄(λ) mot λ**
- x-axel: λ, 0,0–5,0, rutnät/etiketter var 0,5.
- y-axel: f₁₄(λ), 1,0–5,5, rutnät/etiketter var 0,5.
- En kurva: börjar i 1,0 med horisontell tangent, krökt till λ = 1 (f = 1,5), därefter rät linje till ≈5,1 vid λ = 5.
- Kontroll: avläst stämmer med formeln inom ≈0,5 % (λ=0,6 → 1,204/1,204; 1,4 → 1,862/1,860;
  2,75 → 3,080/3,075; 4,6 → 4,741/4,740).

| λ | f₁₄ formel | f₁₄ avläst |
|---|---|---|
| 0,00 | 1,000 | — |
| 0,25 | 1,038 | 1,036 |
| 0,50 | 1,146 | — |
| 0,75 | 1,305 | 1,303 |
| 1,00 | 1,500 | — |
| 1,25 | 1,725 | 1,724 |
| 1,50 | 1,950 | — |
| 1,75 | 2,175 | 2,171 |
| 2,00 | 2,400 | — |
| 2,25 | 2,625 | 2,624 |
| 2,50 | 2,850 | — |
| 2,75 | 3,075 | 3,080 |
| 3,00 | 3,300 | — |
| 3,25 | 3,525 | 3,534 |
| 3,50 | 3,750 | — |
| 3,75 | 3,975 | 3,978 |
| 4,00 | 4,200 | — |
| 4,25 | 4,425 | 4,425 |
| 4,50 | 4,650 | — |
| 4,75 | 4,875 | — |
| 5,00 | 5,100 | — |

---

### Foto 20 — bok s. 280: Kap 23 Brottmekanik (23.10 Elementarfall forts.)

(Endast vänstersidan s. 280 är fotograferad; högersidan syns inte.)

**Avsnitt & rubriker**
- s. 280 (sidhuvud "KAP 23 BROTTMEKANIK"): **Sfär under inre övertryck med ekvatoriell genomgående spricka.**
- Bildtext under grafen: **"Geometrifunktion för fall 15."**
- Nederst till vänster, utanför sidan (troligen på något som ligger under boken), syns texten
  "Formelsamling i hållfasthetslära" — hör inte till sidans innehåll.

**Villkor:** `r ≫ t ,  a ≫ t`

Figur: tunnväggig sfär, radie r (diameter 2r), väggtjocklek t, inre övertryck p₀; genomgående spricka längs
ekvatorn med längd 2a.

- `σ₀ = p₀ r/(2t)`   (membranspänning i sfären)
- `K_I = σ₀ √(πa) f₁₅(λ)`
- där `λ = a/(r t)^{1/2}`
- `f₁₅(λ) = (1 + 1,41λ² + 0,04λ³)^{1/2}`

Referenser: H. Tada, P.C. Paris, G.R. Irwin, *The Stress Analysis of Cracks Handbook*, Del Research Corp, 1973;
F. Erdogan, J.J. Kibler, *Int. J. of Fract. Mech.* 5 (1969) p. 229.

**Graf: f₁₅(λ) mot λ ("Geometrifunktion för fall 15")**
- x-axel: λ, 0,0–4,0, rutnät/etiketter var 0,5.
- y-axel: f₁₅(λ), 1,0–5,0, rutnät/etiketter var 0,5.
- En kurva: start 1,0 med horisontell tangent, därefter nästan rätlinjig; når övre kanten 5,0 vid λ ≈ 3,93.
- Kontroll: avläst stämmer med formeln inom ≈1 % (λ=0,6 → 1,230/1,231; 1,25 → 1,811/1,811;
  2,25 → 2,93/2,932; 2,75 → 3,527/3,535; 3,75 → 4,75/4,79).

| λ | f₁₅ formel | f₁₅ avläst |
|---|---|---|
| 0,00 | 1,000 | — |
| 0,25 | 1,043 | 1,037 |
| 0,50 | 1,165 | — |
| 0,75 | 1,345 | 1,347 |
| 1,00 | 1,565 | — |
| 1,25 | 1,811 | 1,811 |
| 1,50 | 2,075 | — |
| 1,75 | 2,352 | 2,356 |
| 2,00 | 2,638 | — |
| 2,25 | 2,932 | 2,93 |
| 2,50 | 3,231 | — |
| 2,75 | 3,535 | 3,527 |
| 3,00 | 3,843 | — |
| 3,25 | 4,155 | 4,146 |
| 3,50 | 4,471 | — |
| 3,75 | 4,789 | ≈4,75 |
| 4,00 | 5,111 (över grafens 5,0) | — |

---

## Sammanfattning foto 14–20 (fall i 23.10 Elementarfall, s. 268–280)

| Fall/funktion | Geometri | Bok s. | Formel i boken? | Graf |
|---|---|---|---|---|
| f₃(s), s=a/(r+a) | Sprickor från cirkulärt hål i oändlig skiva | 268 | ja | s 0–1, f 1,0–3,4 |
| f₄(a/W) | Dubbla kantsprickor i strimla, föreskriven randlast (h/W ≥ 2) | 269 | ja (α₀…α₆) | a/W 0–0,8, f 1,1–1,5 |
| f₅(a/W) | Kantspricka i strimla, enaxlig dragning | 270 | ja | a/W 0–0,7, f 1–6 |
| f₆(a/W) | Kantspricka i strimla, böjning (σ₀ = 6M/(tW²)) | 271 | ja | a/W 0–0,7, f 1–3 |
| f₇(a/c, a/t) | Elliptisk ytspricka (Newman–Raju) | 272 | ja | a/t 0–0,8, a/c = 0…1,0 |
| f₈(a/c, a/t) | Elliptisk inre spricka (Newman–Raju) | 273 | ja | a/t 0–0,8, a/c = 0…0,8 |
| f₉(a/D) | Anvisad cylindrisk stång | 274 | ja | a/D 0–0,4, f 1–5 |
| f₁₀(a/W) | CT-provstav (K_I = P f₁₀/(tW^{1/2})) | 275 | ja | a/W 0,4–0,7, f 6–22 |
| f₁₁(a/W) | Trepunkts böjprovstav SEN(B) (K_I = Ps f₁₁/(tW^{3/2})) | 276 | ja | a/W 0,4–0,7, f 1,5–6 |
| (DCB) | Double cantilevered beam | 277 | ja (slutna uttryck) | ingen graf |
| f₁₃(a/W) | Platta med central genomgående spricka, böjning (σ₀ = 6M₀/t²) | 278 | **nej — endast graf** | a/W 0–0,5, f 1,00–1,16 |
| f₁₄(λ) | Cylinder, inre övertryck, longitudinell spricka (σ₀ = p₀r/t) | 279 | ja | λ 0–5, f 1–5,5 |
| f₁₅(λ) | Sfär, inre övertryck, ekvatoriell spricka (σ₀ = p₀r/(2t)) | 280 | ja | λ 0–4, f 1–5 |

Alla grafer med formel har kontrollerats mot formeln (avvikelse ≤ 1–2 %); formelvärdena i tabellerna är därför
de säkraste. f₁₃ är den enda helt digitaliserade kurvan (±0,002).



---

## Anteckningar D — Foto 21–26 (Hållfasthetslärans handbok, kap. 25 Utmattning m.m.)

### Foto 21 — bok s. 295 (höger sida; vänster sida s. 294 endast skymtad i kanten): 25.3 Högcykelutmattning — 25.3.2.2 Reduktionsschema för Haighdiagrammet, 25.3.2.3 Bedömning av säkerhet mot utmattning

**Sidhuvud:** "25.3 HÖGCYKELUTMATTNING 295".

**Vänster sida (s. 294, delvis synlig, avskuren):** Kanten av en tabell med rubrik "...atablad" (Datablad) och kolumn "Vrid". Läsbara fragment: `0 ± τ_uv`, `τ_uvp ± τ_uvp`, `τ_uv ≈ 0,6σ_ur` (förekommer två gånger, i två olika rader). Nederst skymtar text "...edsatt i förekom-... ...hållfasthetsvärden" [resten oläsligt/utanför bild]. (Tolkning: vridutmattningsgränsen τ_uv ≈ 0,6·σ_ur, där σ_ur = utmattningsgräns vid växlande böjning/drag.)

#### 25.3.2.2 Reduktionsschema för Haighdiagrammet (tabell/schema)

Schemat har tre kolumner: **Ämnesstorlek** | **Anvisningsverkan och Storleksberoende** | **Ytbeskaffenhet**.

| Ämnesstorlek | Anvisningsverkan och storleksberoende | Ytbeskaffenhet |
|---|---|---|
| **Gjuten produkt:** λ enligt diagram för teknologisk dimensionsfaktor (diagrammet finns inte på foto 21–26). **Annars:** λ = 1 | **Anvisning finns:** K_t ≠ 1. `K_f = 1 + q(K_t − 1)`. Storleksberoende innefattas via q som beror av kälradien ⇒ `K_d = 1`. "Se kommentar om drag-tryck sidan 293." | Faktorn K_r erhålls ur diagram som beaktar ytfinhet och materialets brottspänning (jfr fig. 25.11/25.12, foto 24) |
| (samma) | **Anvisning saknas** (lokal spänning beräknad med t.ex. FEM): `K_f = 1`. **Drag:** K_d kan beaktas enligt Weibull men detta utelämnas vanligen vid måttlig storlek. **Böj-/vrid-last:** K_d erhålls enligt Kuhn och Hardrath ur figur 25.10. | (samma) |

Sista raden i schemat (spänner över alla kolumner):

- Total reduktion sker med faktorn **λ/(K_f K_d K_r)** vid konstant σ_m, så att
  `(σ_m, σ_a)` reduceras till `(σ_m, σ_a · λ/(K_f K_d K_r))`
  (dvs. Haighdiagrammets amplitudkurva skalas ned i σ_a-led med faktorn λ/(K_f K_d K_r), medelspänningen oförändrad.)
- "Andra reduktionsstrategier förekommer vilket diskuteras i referenslitteraturen."

Symboler: K_t = teoretisk (elastisk) spänningskoncentrationsfaktor; K_f = utmattningsanvisningsfaktor (effektiv); q = kälkänslighetsfaktor (notch sensitivity, fig. 25.9); K_d = dimensions-/volymfaktor (storleksberoende); K_r = ytfaktor (ytjämnhet); λ = teknologisk dimensionsfaktor (för gjutna produkter).

(Ingen ekvationsnumrering syns på denna sida.)

#### 25.3.2.3 Bedömning av säkerhet mot utmattning

Text (ordagrant i sammandrag):
- Den lokala mittspänningen och spänningsamplituden, *arbetspunkten*, läggs in i diagrammet för bedömning av säkerheten mot utmattning, figur 25.6.c.
- Om maximala spänningen σ_m + σ_a överstiger sträckgränsen R_p0,2 kan en *fiktiv arbetspunkt* markeras med mittspänningen `σ_m = R_p0,2 − σ_a`. Orsaken: gynnsamma egenspänningar uppkommer lokalt efter plasticering.
- I det reducerade diagrammet, som avser utmattningsgränsen med brottsannolikheten 50 %, visar arbetspunktens läge om säkerhet mot utmattning föreligger. Säkerheten definieras som förhållandet mellan den last som ger utmattning och den aktuella lasten.

Säkerhetsfaktorer (punkter avser fig. 25.6.c; O = origo, A = arbetspunkt):
- Säkerhet mot ökande σ_a vid σ_m = konstant: `n_a = B''A / BA`
- Säkerhet mot ökande σ_m vid σ_a = konstant: `n_m = A'''O / AO`
- Säkerhet mot ökande (σ_m, σ_a) vid konstant R (proportionell ökning, radiellt från origo): `n_R = B'O / BO`

(Exakt punktbeteckningar läses som B''A/BA, A'''O/AO, B'O/BO — punktbeteckningarna definieras i fig. 25.6.c som inte syns på detta foto.)

---

### Foto 22 — bok s. 298 (vänster sida, helt synlig) + kant av s. 299 (höger, endast fragment): Kap 25 Utmattning — Figur 25.8 (Neuberkonstant A), Figur 25.9 (kälkänslighetsfaktor q)

**Sidhuvud:** "298 KAP 25 UTMATTNING". (Svag spegelvänd genomlysningstext från baksidan syns i bakgrunden — ej del av sidan.)

Ingen löptext eller ekvation på s. 298 utöver de två figurerna.

#### Figur 25.8 Elementarradie A (Neuberkonstanten) för stål som funktion av R_m (enligt Kuhn och Hardrath NACA TN 2805)

- x-axel: R_m / MPa, linjär 0–2000, rutnät var 500 MPa.
- vänster y-axel: √A / mm^{1/2}, linjär 0–0,8, rutnät var 0,2.
- höger y-axel: A / mm (icke-linjär, = (√A)²), markeringar 0,01; 0,05; 0,1; 0,2; 0,3; 0,4; 0,5. (Kontroll: markeringen 0,1 ligger vid √A ≈ 0,31 ✓.)
- En kurva, monotont avtagande, från ca (R_m ≈ 365 MPa, √A ≈ 0,65) till ca (R_m ≈ 1780 MPa, √A ≈ 0,02).
- Används i Neubers formel för kälkänslighet: q = 1/(1+√(A/ρ)) (formeln själv står inte på denna sida; jfr fig. 25.9 som stämmer med den inom ca ±0,03).

Digitaliserad (perspektivkorrigerad mot rutnätet, automatisk kurvföljning; osäkerhet ca ±0,01 i √A, något större >1500 MPa där A är litet):

| R_m [MPa] | √A [mm^½] | A [mm] |
|---|---|---|
| 365 (kurvans start) | 0,65 | 0,42 |
| 400 | 0,574 | 0,33 |
| 450 | 0,495 | 0,245 |
| 500 | 0,436 | 0,19 |
| 550 | 0,396 | 0,157 |
| 600 | 0,365 | 0,133 |
| 700 | 0,310 | 0,096 |
| 800 | 0,262 | 0,069 |
| 900 | 0,217 | 0,047 |
| 1000 | 0,176 | 0,031 |
| 1100 | 0,148 | 0,022 |
| 1200 | 0,122 | 0,015 |
| 1300 | 0,101 | 0,010 |
| 1400 | 0,082 | 0,0067 |
| 1500 | 0,065 | 0,0042 |
| 1600 | 0,046 | 0,0021 |
| 1700 | 0,031 | 0,0009 |
| 1780 (kurvans slut) | ≈0,02 | ≈0,0004 |

(Jämförelse: Shigley/Kuhn–Hardrath-tabell omräknad till mm^½ ger 0,655 @345; 0,40 @552; 0,31 @689; 0,25 @827; 0,20 @965 MPa — stämmer väl upp till ~1000 MPa; boken ger något lägre värden vid hög R_m.)

#### Figur 25.9 Kälkänslighetsfaktor q för stål

- x-axel: ρ / mm (kälradie), **logaritmisk**, 0,05 (vänsterkant) till 10 (högerkant). Huvudlinjer vid 0,05 – 0,1 – 0,2 – 0,5 – 1 – 2 – 5 – 10; delstreck vid 0,06–0,09; 0,3; 0,4; 0,6–0,9; 3; 4; 6–9. Etiketter: 0,1; 0,5; 1; 2; 5; 10.
- y-axel: q, linjär 0–1,0, rutnät var 0,1 (etiketter 0,5 och 1,0).
- Fem kurvor "Stål med R_m (MPa)": 1600, 1300, 1000, 700, 400 (de raka sneda linjerna nedåt höger är bara hänvisningslinjer från etiketterna till kurvorna). Högst R_m ger högst q (överst = 1600, nederst = 400).

Digitaliserat (perspektiv-/sidböjningskorrigerat via rutnätet, automatisk kurvföljning, utjämnat; osäkerhet ca ±0,01–0,015 i q; vid ρ = 0,05 och 10 extrapolerat från kurvändarna):

| ρ [mm] | R_m=400 | 700 | 1000 | 1300 | 1600 |
|---|---|---|---|---|---|
| 0,05 | 0,28 | 0,405 | 0,52 | 0,645 | 0,82 |
| 0,07 | 0,326 | 0,451 | 0,558 | 0,686 | 0,844 |
| 0,1 | 0,373 | 0,498 | 0,601 | 0,725 | 0,866 |
| 0,15 | 0,423 | 0,549 | 0,649 | 0,765 | 0,889 |
| 0,2 | 0,459 | 0,583 | 0,681 | 0,790 | 0,902 |
| 0,3 | 0,508 | 0,630 | 0,724 | 0,822 | 0,919 |
| 0,4 | 0,544 | 0,662 | 0,752 | 0,842 | 0,929 |
| 0,5 | 0,571 | 0,686 | 0,772 | 0,857 | 0,937 |
| 0,7 | 0,612 | 0,721 | 0,800 | 0,877 | 0,946 |
| 1 | 0,654 | 0,756 | 0,827 | 0,896 | 0,955 |
| 1,5 | 0,699 | 0,793 | 0,855 | 0,915 | 0,964 |
| 2 | 0,729 | 0,816 | 0,872 | 0,927 | 0,969 |
| 3 | 0,767 | 0,846 | 0,894 | 0,941 | 0,976 |
| 4 | 0,790 | 0,864 | 0,907 | 0,948 | 0,979 |
| 5 | 0,807 | 0,877 | 0,916 | 0,953 | 0,982 |
| 7 | 0,830 | 0,892 | 0,928 | 0,958 | 0,984 |
| 10 | 0,853 | 0,905 | 0,936 | 0,960 | 0,984 |

Kontroll mot Neuber q = 1/(1+√A/√ρ) med √A från fig. 25.8: avvikelse ≤ ca 0,035 överallt (t.ex. R_m=700, ρ=1: Neuber 0,763 vs avläst 0,756).

#### Fragment av s. 299 (höger sida, kraftigt avskuren i fotots kant — fullständig sida finns inte i foto 21–26)
Läsbart:
- Rubrik **"Geometriskt volymsber[oende]"**: "Olika stora prover uttagna ... [-]perna, s.k. geometriskt sto[rleksberoende] ... elastiskt-plastiska effekte[r] ..." [resten avskuret]
- Rubrik **"Statistiskt storleksbero[ende]"**: "En statistiskt betingad ..." [avskuret]
- Formel: `K_d = (Y/Y_0)^{1/m}` (ekv.nr avskuret) — Weibull-baserad volym-/storleksfaktor; Y = (effektiv) högpåkänd volym/yta, Y_0 = referensprovets.
- "För en kompone[nt] ... yta beräknas enligt": `Y_e = ∫_Y (σ/σ_[max])^m dY` [avskuret]
- "För provstav ...": `Y_e = 1,7ρ ...` [resten avskuret/oläsligt]
- "Materialk[onstanten] ... Man har fun[nit] ...": `m = 3[?]...` och `m = 2[?]...` [värden avskurna — oläsligt]
- Rubrik **"Storleks[...]"**: "För att ... volymf[aktor] ..." , en formel som börjar med "K..." [avskuret]

---

### Foto 23 — bok s. 300: Kap 25 Utmattning — Figur 25.10 (geometrisk volymfaktor), "Inverkan av ytojämnhet K_r", ekv. (25.10)

**Sidhuvud:** "300 KAP 25 UTMATTNING". (I högra kanten skymtar "1/K_r" — y-axeletikett till figuren på nästa sida, fig. 25.11/25.12, se foto 24.)

#### Figur 25.10 Geometrisk volymfaktor för böj- och vridbelastning

- x-axel: "Diameter eller tjocklek / mm", linjär 0–120 mm (rutnät var 20 mm), därefter ett brutet avsnitt och en kolumn märkt **∞** (mm) längst till höger.
- y-axel: **1/K_d**, linjär 0,6–1,0, rutnät var 0,05 (etiketter 0,6; 0,7; 0,8; 0,9; 1,0).
- Fem heldragna kurvor som alla utgår från (d ≈ 7,5–8 mm, 1/K_d = 1,0) och faller, plana ut; heldragna till d ≈ 125 mm, därefter **streckade** fram till asymptotvärdet vid d = ∞.
- Kurvetiketter (via hänvisningslinjer, kontrollerat genom att följa linjerna): "Stål R_m = 1500", "1000", "600", "400", "Aluminiumleg." — ordningen uppifrån och ned: **1500 (överst, minst storleksinverkan) – 1000 – 600 – 400 – Aluminiumlegering (underst, störst inverkan)**.
- Används enligt reduktionsschemat (foto 21) för K_d vid böj-/vridlast när anvisning saknas (Kuhn och Hardrath).

Digitaliserat (perspektivkorrigerat; osäkerhet ±0,005 för d ≥ 25 mm; för d < 20 mm ligger kurvorna i ett tätt knippe — värdena där är uppskattningar ±0,01–0,015):

| d [mm] | Stål 1500 | Stål 1000 | Stål 600 | Stål 400 | Al-leg. |
|---|---|---|---|---|---|
| ≈8 (startpunkt) | 1,00 | 1,00 | 1,00 | 1,00 | 1,00 |
| 10 | ≈1,00 | ≈0,997 | ≈0,99 | ≈0,987 | ≈0,984 |
| 15 | ≈0,996 | 0,988 | ≈0,972 | ≈0,962 | ≈0,952 |
| 20 | 0,993 | 0,982 | 0,956 | 0,946 | ≈0,93 |
| 25 | 0,991 | 0,977 | 0,949 | 0,932 | 0,912 |
| 30 | 0,989 | 0,973 | 0,941 | 0,920 | 0,899 |
| 40 | 0,986 | 0,967 | 0,931 | 0,901 | 0,880 |
| 50 | 0,983 | 0,963 | 0,923 | 0,890 | 0,868 |
| 60 | 0,982 | 0,960 | 0,916 | 0,881 | 0,859 |
| 70 | 0,981 | 0,957 | 0,911 | 0,875 | 0,852 |
| 80 | 0,980 | 0,953 | 0,907 | 0,869 | 0,848 |
| 90 | 0,979 | 0,952 | 0,903 | 0,865 | 0,843 |
| 100 | 0,979 | 0,951 | 0,900 | 0,861 | 0,838 |
| 110 | 0,979 | 0,949 | 0,897 | 0,858 | 0,835 |
| 120 | 0,978 | 0,947 | 0,892 | 0,855 | 0,831 |
| 125 (heldragen slut) | 0,978 | 0,947 | 0,890 | 0,852 | 0,829 |
| **∞** (streckad, slutvärde) | **0,97** | **0,93** | **0,86** | **0,80** | **0,755** |

(Streckade delen mellan 125 mm och ∞ är en schematisk övergång, ej skalenlig i x.)

#### Inverkan av ytojämnhet K_r (löptext)

"Utmattningssprickor initieras ofta i ytan av kroppen och ytbeskaffenheten (ytjämnhet, restspänningar, sammansättning och metallografisk struktur) är av stor betydelse. Gynnsamt är hög ytfinhet, tryckspänningar i ytan från plastisk bearbetning eller värmebehandling. Ytbeläggningar kan sätta ned den nominella utmattningshållfastheten, även om de förbättrar den i vissa avseenden t.ex. genom att förhindra korrosion. Nötning, nötningskorrosion, spänningskorrosion sänker utmattningshållfastheten.

Hänsyn till yteffekter tas genom *ytfaktorn K_r* som för stål bestäms ur figur 25.11 eller figur 25.12. Mellan *medelytavvikelsen R_a* och *profildjupet R_t* råder sambandet"

`(25.10)  R_a = R_t / 4`

---

### Foto 24 — bok s. 301: 25.3 Högcykelutmattning — Figur 25.11 (ytfaktor, obearbetad yta), Figur 25.12 (ytfaktor, bearbetad yta)

**Sidhuvud:** "25.3 HÖGCYKELUTMATTNING 301". Vänster sida (s. 300) syns bara som radslut i kanten ("...het, ...n-, ...d-, ...de, ...s-, 1") — samma text som i foto 23. Ingen löptext eller ekvation på s. 301, bara två figurer.

#### Figur 25.11 Ytfaktor enligt Lehr för obearbetad yta

- x-axel: R_m [MPa], linjär 0–1500 (etiketter 0, 500, 1000, "1500 MPa"); fint rutnät var 100 MPa (vänster ram = 0, höger ram = 1500).
- y-axel: 1/K_r, linjär 0–1,0 (etiketter 0; 0,2; 0,4; 0,6; 0,8; 1,0); rutnät var 0,05.
- Två kurvor: **"valshud"** (övre) och **"obearbetad smidd yta"** (undre). Båda börjar vid R_m ≈ 270 MPa och går till 1500 MPa.

Digitaliserat (rutnätet maskat bort, kurvan avläst mellan rutlinjerna, utjämnat med 3:e grads polynom; rms-avvikelse 0,0024; uppskattad osäkerhet ±0,01):

| R_m [MPa] | valshud | obearbetad smidd yta |
|---|---|---|
| ≈270 (kurvstart) | ≈0,80 | ≈0,68 |
| 300 | 0,774 | 0,659 |
| 400 | 0,710 | 0,597 |
| 500 | 0,651 | 0,541 |
| 600 | 0,596 | 0,491 |
| 700 | 0,546 | 0,445 |
| 800 | 0,501 | 0,404 |
| 900 | 0,459 | 0,368 |
| 1000 | 0,421 | 0,337 |
| 1100 | 0,388 | 0,310 |
| 1200 | 0,357 | 0,287 |
| 1300 | 0,331 | 0,267 |
| 1400 | 0,307 | 0,252 |
| 1500 | 0,287 | 0,240 |

#### Figur 25.12 Ytfaktor … för bearbetad yta
(Figurtexten är avskuren nedtill i fotot; läsbart: "...för bearbetad yta". Av texten s. 300: "ytfaktorn K_r som för stål bestäms ur figur 25.11 eller figur 25.12".)

- x-axel: **R_a [µm]**, **logaritmisk**, från 0,25 µm (vänster ram) till ≈250 µm (höger ram). Etiketter 0,25; 1,0; 10,0; "100 µm". Rutlinjer vid 0,3–0,9; 1–9; 10–90; 100; 200.
- y-axel: 1/K_r, linjär 0–1,0, rutnät var 0,05 (etiketter 0; 0,2; 0,4; 0,6; 0,8; 1,0 — obs: tryckta etiketten "1,0" sitter något för lågt; övre ramen = 1,0, kontrollerat mot de övriga etiketterna).
- Åtta kurvor "R_m MPa": 400, 500, 600, 700, 800, 900, 1000, 1100 (hänvisningslinjer från etikettlistan i mitten). Högre R_m ⇒ lägre 1/K_r (400 överst, 1100 underst). 400-kurvan börjar först vid R_a ≈ 1 µm strax under 1,0 (för mindre R_a gäller ≈1,0); 500 och 600 börjar nära 1,0 vid vänsterkanten.
- (Samband R_a = R_t/4, ekv. (25.10), om profildjup R_t är givet.)

Digitaliserat (perspektivkorrigerat, rutnätet maskat bort, automatisk kurvföljning, utjämnat; uppskattad osäkerhet ±0,01–0,015; "—" = utanför kurvan; värden vid 250 µm för 700–1100 är kort extrapolerade, ±0,02):

| R_a [µm] | 400 | 500 | 600 | 700 | 800 | 900 | 1000 | 1100 |
|---|---|---|---|---|---|---|---|---|
| 0,25 | ≈1,00 | ≈0,99 | ≈0,99 | 0,983 | 0,971 | ≈0,95 | 0,939 | 0,926 |
| 0,4 | ≈1,00 | ≈0,99 | 0,987 | 0,967 | 0,952 | 0,934 | 0,919 | 0,902 |
| 0,6 | ≈1,00 | 0,989 | 0,979 | 0,954 | 0,935 | 0,915 | 0,897 | 0,878 |
| 1 | ≈0,99 | 0,983 | 0,965 | 0,936 | 0,909 | 0,884 | 0,862 | 0,844 |
| 1,6 | 0,990 | 0,972 | 0,947 | 0,914 | 0,879 | 0,850 | 0,825 | 0,807 |
| 2,5 | 0,985 | 0,960 | 0,927 | 0,890 | 0,846 | 0,814 | 0,787 | 0,770 |
| 4 | 0,977 | 0,944 | 0,900 | 0,858 | 0,807 | 0,774 | 0,745 | 0,728 |
| 6 | 0,968 | 0,927 | 0,873 | 0,826 | 0,772 | 0,736 | 0,706 | 0,689 |
| 10 | 0,951 | 0,897 | 0,832 | 0,780 | 0,723 | 0,685 | 0,654 | 0,636 |
| 16 | 0,926 | 0,859 | 0,787 | 0,731 | 0,673 | 0,632 | 0,601 | 0,580 |
| 25 | 0,893 | 0,814 | 0,738 | 0,679 | 0,620 | 0,577 | 0,544 | 0,519 |
| 40 | 0,845 | 0,757 | 0,679 | 0,619 | 0,558 | 0,511 | 0,475 | 0,446 |
| 60 | 0,796 | 0,700 | 0,624 | 0,562 | 0,498 | 0,450 | 0,409 | 0,377 |
| 100 | 0,722 | 0,620 | 0,548 | 0,483 | 0,419 | 0,367 | 0,325 | 0,289 |
| 160 | 0,643 | 0,542 | 0,473 | 0,403 | 0,350 | 0,294 | 0,258 | 0,223 |
| ≈250 (höger ram) | 0,554 | 0,465 | 0,398 | ≈0,365 | ≈0,32 | ≈0,26 | ≈0,23 | ≈0,19 |

---

### Foto 25 — bok s. 338: Kap 30 Tvärsnitt — 30.1.1 Parallellförflyttning av axlar, Steiners sats

**Sidhuvud:** "338 KAP 30 TVÄRSNITT". (I högerkanten skymtar början av s. 339: "30.1…" och "Me[d]…" — oläsligt i övrigt. Svag spegelvänd genomlysning från baksidan, bl.a. "KAP 30 TVÄRSNITT" och "30.1 DEFINITIONER AV YTSTORHETER…" — tillhör inte denna sida.)

#### 30.1.1 Parallellförflyttning av axlar, Steiners sats
"Om origo för koordinatsystemet yz ligger i ytans A tyngdpunkt gäller med beteckningar enligt figur 30.2"

`(30.4)`
```
S_η   = b·A
S_ζ   = a·A
I_η   = I_y + b²·A
I_ζ   = I_z + a²·A
D_ηζ  = D_yz + a·b·A
```
"(a och b med tecken)"

Symboler: yz = tyngdpunktssystem (origo i TP); ηζ = parallellförflyttat system; a = TP:s η-koordinat, b = TP:s ζ-koordinat i ηζ-systemet; S = statiskt moment (förstamoment), I = areatröghetsmoment, D = deviationsmoment (produktmoment).

**Figur 30.2 Beteckningar för parallellförflyttning.** Godtycklig yta A med tyngdpunkt TP; axlar y (horisontell) och z (vertikal) genom TP; parallella axlar η (horisontell, på avståndet b under TP) och ζ (vertikal, på avståndet a till vänster om TP). Avstånden a (längs η) och b (längs ζ) markerade.

"Upprepad användning av *Steiners sats* för tvärsnitt som består av delar med kända egenskaper ger areatröghetsmomentet I_η (I_ζ, D_ηζ) för hela tvärsnittet, figur 30.3"

`(30.5)  I_η = Σ_i ( I_yi + b_i² A_i )`

**Figur 30.3 Steiners sats för enkelsymmetriskt tvärsnitt med kända delar.** T-tvärsnitt: del (1) = liggande fläns överst med tyngdpunkt TP₁, area A₁, egen axel y₁; del (2) = liv nedanför med TP₂, A₂, axel y₂. Hela tvärsnittets tyngdpunkt TP med axel η. b₁ = avstånd från η upp till y₁, b₂ = avstånd från η ned till y₂ (med tecken).

(Inga grafer/tabeller på sidan.)

---

### Foto 26 — bok s. 368–369 (uppslaget fotograferat roterat 90°; diagrammen står upprätt i bilden): Kap 32 Formfaktorer — Tabell 32.1 och Tabell 32.2 Formfaktorer för plattstavar (K_t-diagram)

**Sidhuvuden (roterade):** "368 KAP 32 FORMFAKTORER" och "32.2 PLATTSTAVAR OCH AXLAR 369". Tabellrubriker: "**Tabell 32.1** Formfaktorer för plattstavar" (s. 368, två diagram: avsatts med hålkäl, drag resp. böjning) och "**Tabell 32.2** Formfaktorer för plattstavar" (s. 369, två diagram: dubbelsidig U-anvisning (spår), drag resp. böjning). I vänsterkanten skymtar "Formelsamling i hållfasthetslära KTH" (sidfot). Blyertsanteckning nedtill: "σ_max = K_t σ_nom = …" (handskriven, ej boktext).

Gemensamt: y-axel **K_t** (teoretisk spänningskoncentrationsfaktor), linjär 1,0–3,0, rutnät var 0,1 (etiketter var 0,2). x-axel **ρ/b** (ρ = kälradie/anvisningsradie, b = minsta bredd). Alla diagram: "Godstjocklek h." (plattans tjocklek h vinkelrätt mot bildplanet). Max spänning: σ_max = K_t · σ_nom. Rutnätet är "trappstegsformat" (saknas uppe till höger). Kurvparameter B/b (B = större bredd). Alla kurvor digitaliserade med perspektivkorrigering mot rutnätet; brant vänsterdel avläst radvis, flack del kolumnvis, sammanfogat med utjämnande spline. Uppskattad osäkerhet: ±0,02 i K_t där kurvan är flack (ρ/b ≥ 0,05), ±0,05 i de branta delarna (ρ/b < 0,04, där ett litet fel i ρ/b ger stort fel i K_t). "—" = kurvan finns inte där (börjar längre till höger / går ut över K_t = 3,0).

#### Tabell 32.1, vänster diagram (s. 368): Avsatt plattstav (hålkäl på båda sidor) — **dragning**
- Skiss: platta med bredd B som via hålkälar med radie ρ övergår i bredd b; last P (drag) i båda ändar.
- `σ_nom = P/(b h)`
- x-axel ρ/b: 0–0,25 (rutnät var 0,02; etiketter 0; 0,10; 0,20).
- Kurvor B/b = 2,00; 1,50; 1,20; 1,10; 1,05; 1,02; 1,01 (överst → underst).
- Kurvstarter: B/b = 2,00 når K_t = 3,0 vid ρ/b ≈ 0,042; 1,50 vid ≈ 0,032; 1,20 vid ≈ 0,018. Kurvorna för 1,10 / 1,05 / 1,02 / 1,01 börjar (vid ρ/b ≈ 0,018–0,022) på K_t ≈ 2,63 / 2,29 / 1,86 / 1,66.

| ρ/b | 2,00 | 1,50 | 1,20 | 1,10 | 1,05 | 1,02 | 1,01 |
|---|---|---|---|---|---|---|---|
| 0,02 | — | — | 2,93 | 2,54 | 2,27 | 1,84 | (start ≈1,66 vid 0,022) |
| 0,025 | — | — | 2,77 | 2,38 | 2,11 | 1,78 | 1,61 |
| 0,03 | — | — | 2,64 | 2,24 | 2,01 | 1,71 | 1,54 |
| 0,035 | — | 2,91 | 2,53 | 2,13 | 1,92 | 1,66 | 1,49 |
| 0,04 | — | 2,80 | 2,42 | 2,05 | 1,84 | 1,61 | 1,44 |
| 0,05 | 2,84 | 2,61 | 2,24 | 1,94 | 1,73 | 1,53 | 1,37 |
| 0,06 | 2,68 | 2,46 | 2,11 | 1,86 | 1,65 | 1,47 | 1,32 |
| 0,07 | 2,55 | 2,34 | 2,02 | 1,79 | 1,59 | 1,43 | 1,28 |
| 0,08 | 2,44 | 2,24 | 1,94 | 1,73 | 1,54 | 1,39 | 1,25 |
| 0,09 | 2,34 | 2,16 | 1,87 | 1,68 | 1,51 | 1,36 | 1,24 |
| 0,10 | 2,27 | 2,08 | 1,81 | 1,64 | 1,48 | 1,34 | 1,23 |
| 0,12 | 2,14 | 1,97 | 1,72 | 1,57 | 1,44 | 1,30 | 1,20 |
| 0,14 | 2,04 | 1,88 | 1,65 | 1,51 | 1,41 | 1,27 | 1,18 |
| 0,16 | 1,96 | 1,82 | 1,60 | 1,47 | 1,38 | 1,25 | 1,17 |
| 0,18 | 1,88 | 1,77 | 1,56 | 1,44 | 1,36 | 1,24 | 1,15 |
| 0,20 | 1,82 | 1,72 | 1,53 | 1,42 | 1,34 | 1,23 | 1,14 |
| 0,22 | 1,77 | 1,67 | 1,51 | 1,40 | 1,32 | 1,22 | 1,14 |
| 0,24 | 1,74 | 1,64 | 1,49 | 1,38 | 1,31 | 1,21 | 1,14 |
| 0,25 (kurvslut) | 1,72 | 1,64 | 1,48 | 1,38 | 1,31 | 1,20 | 1,14 |

#### Tabell 32.1, höger diagram (s. 368): Avsatt plattstav (hålkäl på båda sidor) — **böjning**
- Skiss: samma geometri, böjmoment M i båda ändar.
- `σ_nom = 6M/(h b²)`
- x-axel ρ/b: 0–0,26 (rutnät var 0,02; etiketter 0; 0,10; 0,20). (Vertikal rutlinje vid ρ/b = 0,01 streckad överst.)
- Kurvor B/b = 6,0; 2,0; 1,20; 1,05; 1,02; 1,01 (överst → underst).
- Kurvstarter: B/b = 6,0 når K_t = 3,0 vid ρ/b ≈ 0,025; 2,0 vid ≈ 0,014; 1,20 vid ≈ 0,009. 1,05 / 1,02 / 1,01 börjar vid ρ/b ≈ 0,008–0,010 på K_t ≈ 2,57 / 2,33 / 2,12.

| ρ/b | 6,0 | 2,0 | 1,20 | 1,05 | 1,02 | 1,01 |
|---|---|---|---|---|---|---|
| 0,01 | — | — | 2,90 | 2,47 | 2,24 | ≈2,1 (start) |
| 0,015 | — | ≈2,95 | 2,63 | 2,30 | 2,09 | 1,96 |
| 0,02 | — | 2,77 | 2,48 | 2,18 | 1,99 | 1,85 |
| 0,03 | 2,93 | 2,62 | 2,32 | 2,03 | 1,85 | 1,71 |
| 0,04 | 2,79 | 2,46 | 2,18 | 1,92 | 1,75 | 1,62 |
| 0,05 | 2,60 | 2,30 | 2,05 | 1,83 | 1,66 | 1,55 |
| 0,06 | 2,44 | 2,16 | 1,94 | 1,76 | 1,60 | 1,50 |
| 0,07 | 2,31 | 2,05 | 1,85 | 1,70 | 1,55 | 1,46 |
| 0,08 | 2,19 | 1,96 | 1,79 | 1,65 | 1,51 | 1,42 |
| 0,10 | 2,01 | 1,83 | 1,69 | 1,58 | 1,45 | 1,36 |
| 0,12 | 1,88 | 1,73 | 1,61 | 1,52 | 1,40 | 1,31 |
| 0,14 | 1,77 | 1,65 | 1,56 | 1,47 | 1,36 | 1,28 |
| 0,16 | 1,69 | 1,59 | 1,51 | 1,43 | 1,33 | 1,25 |
| 0,18 | 1,62 | 1,53 | 1,47 | 1,40 | 1,30 | 1,23 |
| 0,20 | 1,56 | 1,49 | 1,44 | 1,37 | 1,29 | 1,22 |
| 0,22 | 1,52 | 1,45 | 1,41 | 1,35 | 1,27 | 1,20 |
| 0,24 | 1,48 | 1,42 | 1,39 | 1,33 | 1,26 | 1,19 |
| 0,26 (kurvslut) | 1,45 | 1,39 | 1,37 | 1,31 | 1,25 | 1,19 |

#### Tabell 32.2, vänster diagram (s. 369): Plattstav med dubbelsidig U-anvisning (spår med radie ρ) — **dragning**
- Skiss: platta med bredd B, två motstående spår med bottenradie ρ, minsta bredd b; last P (drag).
- `σ_nom = P/(h b)`
- x-axel ρ/b: 0–0,6 (rutnät var 0,05; etiketter 0; 0,1; …; 0,6).
- Kurvor B/b = ∞; 2,00; 1,20; 1,10; 1,05; 1,02; 1,01 (överst → underst). ∞ och 2,00 ligger mycket nära varandra.
- Kurvstarter: ∞ når K_t = 3,0 vid ρ/b ≈ 0,096; 2,00 vid ≈ 0,078; 1,20 vid ≈ 0,048; 1,10 vid ≈ 0,031; 1,05 vid ≈ 0,016. 1,02 börjar vid ρ/b ≈ 0,018 på K_t ≈ 2,33; 1,01 vid ≈ 0,022 på K_t ≈ 2,0.

| ρ/b | ∞ | 2,00 | 1,20 | 1,10 | 1,05 | 1,02 | 1,01 |
|---|---|---|---|---|---|---|---|
| 0,02 | — | — | — | — | 2,81 | 2,30 | — |
| 0,03 | — | — | — | — | 2,55 | 2,15 | 1,85 |
| 0,04 | — | — | — | 2,78 | 2,41 | 2,01 | 1,74 |
| 0,05 | — | — | 2,94 | 2,58 | 2,28 | 1,91 | 1,66 |
| 0,06 | — | — | 2,78 | 2,48 | 2,18 | 1,83 | 1,59 |
| 0,08 | — | 2,95 | 2,55 | 2,29 | 2,01 | 1,71 | 1,49 |
| 0,10 | 2,90 | 2,69 | 2,37 | 2,14 | 1,89 | 1,62 | 1,42 |
| 0,12 | 2,67 | 2,53 | 2,23 | 2,03 | 1,80 | 1,56 | 1,38 |
| 0,15 | 2,43 | 2,31 | 2,07 | 1,90 | 1,70 | 1,49 | 1,34 |
| 0,20 | 2,16 | 2,07 | 1,89 | 1,74 | 1,59 | 1,41 | 1,29 |
| 0,25 | 1,98 | 1,91 | 1,76 | 1,65 | 1,52 | 1,36 | 1,25 |
| 0,30 | 1,86 | 1,80 | 1,66 | 1,57 | 1,47 | 1,33 | 1,23 |
| 0,35 | 1,75 | 1,70 | 1,60 | 1,51 | 1,43 | 1,30 | 1,21 |
| 0,40 | 1,66 | 1,63 | 1,55 | 1,47 | 1,39 | 1,28 | 1,20 |
| 0,45 | 1,60 | 1,57 | 1,51 | 1,43 | 1,36 | 1,26 | 1,19 |
| 0,50 | 1,55 | 1,52 | 1,47 | 1,40 | 1,33 | 1,24 | 1,18 |
| 0,55 | 1,51 | 1,47 | 1,44 | 1,38 | 1,31 | 1,23 | 1,17 |
| 0,60 (kurvslut) | 1,47 | 1,45 | 1,41 | 1,35 | ≈1,30 | 1,22 | 1,16 |

#### Tabell 32.2, höger diagram (s. 369): Plattstav med dubbelsidig U-anvisning — **böjning**
- Skiss: samma geometri, böjmoment M i båda ändar.
- `σ_nom = 6M/(h b²)`
- x-axel ρ/b: 0–0,6 (rutnät var 0,05; etiketter 0; 0,1; …; 0,6).
- Kurvor B/b = ∞; 1,20; 1,10; 1,05; 1,02; 1,01 (överst → underst). Kurvorna ligger mycket tätt (särskilt ∞/1,20/1,10 och vid ρ/b > 0,4) — osäkerhet ±0,02–0,03 där.
- Kurvstarter: ∞ når K_t = 3,0 vid ρ/b ≈ 0,050; 1,20 vid ≈ 0,038; 1,10 vid ≈ 0,028. 1,05 börjar vid ρ/b ≈ 0,029 på K_t ≈ 2,6; 1,02 vid ≈ 0,025 på ≈ 2,17; 1,01 vid ≈ 0,018 på ≈ 1,96.

| ρ/b | ∞ | 1,20 | 1,10 | 1,05 | 1,02 | 1,01 |
|---|---|---|---|---|---|---|
| 0,02 | — | — | — | — | — | 1,89 |
| 0,03 | — | — | 2,88 | ≈2,56 | 2,04 | 1,74 |
| 0,04 | — | 2,85 | 2,55 | 2,30 | 1,90 | 1,66 |
| 0,05 | 2,95 | 2,63 | 2,38 | 2,15 | 1,81 | 1,59 |
| 0,06 | 2,72 | 2,43 | 2,23 | 2,04 | 1,73 | 1,54 |
| 0,07 | 2,56 | 2,30 | 2,11 | 1,95 | 1,68 | 1,50 |
| 0,08 | 2,42 | 2,17 | 2,01 | 1,87 | 1,63 | 1,47 |
| 0,10 | 2,21 | 1,99 | 1,88 | 1,76 | 1,55 | 1,42 |
| 0,12 | 2,05 | 1,88 | 1,78 | 1,68 | 1,50 | 1,39 |
| 0,15 | 1,87 | 1,75 | 1,68 | 1,59 | 1,45 | 1,34 |
| 0,20 | 1,70 | 1,63 | 1,57 | 1,49 | 1,39 | 1,30 |
| 0,25 | 1,59 | 1,54 | 1,49 | 1,43 | 1,34 | 1,27 |
| 0,30 | 1,51 | 1,47 | 1,43 | 1,38 | 1,31 | 1,25 |
| 0,35 | 1,44 | 1,42 | 1,39 | 1,34 | 1,28 | 1,23 |
| 0,40 | 1,40 | 1,37 | 1,35 | 1,31 | 1,25 | 1,21 |
| 0,45 | 1,36 | 1,34 | 1,32 | 1,29 | 1,23 | 1,19 |
| 0,50 | 1,34 | 1,32 | 1,30 | 1,27 | 1,22 | 1,18 |
| 0,55 | 1,31 | 1,29 | 1,27 | 1,25 | 1,20 | 1,17 |
| ≈0,59 (kurvslut) | 1,29 | ≈1,27 | ≈1,26 | 1,23 | 1,19 | 1,16 |

(Inga ekvationsnummer på dessa sidor; formfaktorerna används som K_t i reduktionsschemat foto 21: K_f = 1 + q(K_t − 1).)

---

## Innehållsöversikt (foto 21–26)
- Foto 21 (s. 295): 25.3.2.2 Reduktionsschema för Haighdiagrammet (λ, K_f = 1+q(K_t−1), K_d, K_r; reduktion σ_a·λ/(K_f K_d K_r)); 25.3.2.3 säkerhetsfaktorer n_a, n_m, n_R.
- Foto 22 (s. 298 + fragment s. 299): Fig. 25.8 Neuberkonstant √A(R_m) (digitaliserad); Fig. 25.9 kälkänslighet q(ρ) för R_m = 400…1600 MPa (digitaliserad); fragment K_d = (Y/Y_0)^{1/m}.
- Foto 23 (s. 300): Fig. 25.10 geometrisk volymfaktor 1/K_d(d) för stål 400–1500 MPa och Al-leg. (digitaliserad); ytjämnhet K_r, ekv. (25.10) R_a = R_t/4.
- Foto 24 (s. 301): Fig. 25.11 ytfaktor 1/K_r(R_m), valshud/smidd yta; Fig. 25.12 ytfaktor 1/K_r(R_a) för bearbetad yta, R_m = 400…1100 MPa (båda digitaliserade).
- Foto 25 (s. 338): 30.1.1 Steiners sats, ekv. (30.4), (30.5), fig. 30.2–30.3.
- Foto 26 (s. 368–369): Tabell 32.1 och 32.2 K_t-diagram för plattstavar (avsats med hålkäl, U-spår; drag och böjning) — alla fyra digitaliserade.
- Obs: Diagrammet för teknologisk storleksfaktor λ (för gjutna produkter) som reduktionsschemat hänvisar till finns **inte** på foto 21–26.


---

## Anteckningar E — foto 27–32 (bok s. 370–377, 386–387, 402–403)

Metod för digitalisering: bilderna renderades i hög upplösning (3750–5000 px). För varje diagram mättes
rutnätets skärningspunkter automatiskt (40–100 st), en polynom-/homografiavbildning (diagramkoordinater ->
bildpixlar) anpassades (restfel ≤ 3–4 px ≈ ±0,005–0,01 i K_t), och mörka kurvsegment lästes av längs
linjer med konstant x. Värdena nedan är medelvärden av avläsningar strax till vänster/höger om varje
x-rutnätslinje. Där kurvor ligger tätt/korsar varandra eller skuggor stör anges större osäkerhet.
Generell osäkerhet om inget annat anges: **±0,02 i K_t** (≈ ±1–2 %).

---

### Foto 27 — bok s. 370–371: Kap 32 Formfaktorer, Tabell 32.3 (forts.) Formfaktorer för plattstavar; 32.2 Plattstavar och axlar, Tabell 32.4 Formfaktorer för cirkulära axlar

Sidhuvuden: s. 370 "KAP 32 FORMFAKTORER", s. 371 "32.2 PLATTSTAVAR OCH AXLAR".
Fotot är taget snett; sidan 370 överst (vriden 90°), s. 371 underst.

#### s. 370, Tabell 32.3 Formfaktorer för plattstavar (forts.) — vänster diagram: platta med excentriskt cirkulärt hål, dragning

- Figur: platta med bredd B, godstjocklek h ("Godstjocklek h."), cirkulärt hål med radie r (diameter 2r),
  hålets centrum på avståndet a från ena kanten. Belastning: jämnt fördelad dragspänning σ₀ i plattans ändar.
- Nominell spänning: `σ_nom = B/(B−2r) · σ₀`
- K_t = σ_max/σ_nom
- y-axel: K_t, 2,0 … 4,0 (rutnät var 0,1; markerat var 0,2). x-axel: r/a, 0 … 0,5 (rutnät var 0,05).
- Kurvparameter: B/a = 2; 2,25; 2,5; 3; 5; ∞.
- Alla kurvor utgår från en gemensam punkt K_t = 3,0 vid r/a ≈ 0–0,02 (litet hål i oändlig platta). B/a = 5-kurvan börjar
  synligt vid r/a ≈ 0,055 (K_t ≈ 2,96).

Digitalisering (K_t), osäkerhet ±0,02 (±0,04 vid r/a ≤ 0,1 där kurvorna ligger tätt):

| r/a | B/a=2 | B/a=2,25 | B/a=2,5 | B/a=3 | B/a=5 | B/a=∞ |
|---|---|---|---|---|---|---|
| 0    | 3,00 | 3,00 | 3,00 | 3,00 | (3,00) | 3,00 |
| 0,05 | 2,87 | 2,88 | 2,90 | 2,96 | ≈2,96 (start) | 3,02 |
| 0,10 | 2,74 | 2,76 | 2,79 | 2,83 | 2,93 | 3,04 |
| 0,15 | 2,63 | 2,66 | 2,71 | 2,78 | 2,90 | 3,06 |
| 0,20 | 2,53 | 2,58 | 2,65 | 2,73 | 2,88 | 3,10 |
| 0,25 | 2,44 | 2,52 | 2,59 | 2,69 | 2,88 | 3,14 |
| 0,30 | 2,37 | 2,47 | 2,55 | 2,68 | 2,91 | 3,19 |
| 0,35 | 2,31 | 2,44 | 2,53 | 2,68 | 2,95 | 3,26 |
| 0,40 | 2,26 | 2,42 | 2,52 | 2,70 | 3,01 | 3,35 |
| 0,45 | 2,21 | 2,41 | 2,54 | 2,75 | 3,10 | 3,47 |
| 0,50 | 2,16 | 2,39 | 2,57 | 2,80 | 3,19 | 3,60 |

Kommentar: B/a=2 är symmetriskt placerat hål (a = B/2) → avtagande kurva; B/a = 3 och 2,5 har minimum
vid r/a ≈ 0,3–0,4; B/a = ∞ (hål nära kant på halvoändlig platta) ökar monotont till ≈ 3,6–3,7 vid r/a = 0,5.

#### s. 370, Tabell 32.3 (forts.) — höger diagram: platta med centriskt cirkulärt hål, böjning (plattböjning, moment M som ger böjspänning över tjockleken h)

- Figur: platta med bredd B, godstjocklek h ("Godstjocklek h."), centralt hål med diameter 2r. Böjande moment M
  i plattans ändar (pilar M ↓ och M ↑ visar böjning ut ur planet, dvs. "plattböjning" över tjockleken h).
- Nominell spänning: `σ_nom = 6M / ((B−2r) h²)`
- y-axel: K_t, 1,0 … 3,0 (rutnät var 0,1). x-axel: r/B, 0 … 0,20 (rutnät var 0,025; markerat 0,05).
- Kurvparameter: r/h = 0; 0,125; 0,25; 0,50; 0,75; 1,0; ∞.

Digitalisering (K_t), osäkerhet ±0,02:

| r/B | r/h=0 | 0,125 | 0,25 | 0,50 | 0,75 | 1,0 | ∞ |
|---|---|---|---|---|---|---|---|
| 0     | 2,97 (≈3,0) | 2,70 | 2,50 | 2,25 | 2,12 | 2,04 | 1,86 |
| 0,025 | 2,85 | 2,60 | 2,39 | 2,17 | 2,04 | 1,96 | 1,79 |
| 0,050 | 2,74 | 2,50 | 2,29 | 2,08 | 1,96 | 1,87 | 1,70 |
| 0,075 | 2,63 | 2,41 | 2,21 | 2,00 | 1,88 | 1,80 | 1,63 |
| 0,100 | 2,54 | 2,32 | 2,13 | 1,92 | 1,80 | 1,72 | 1,56 |
| 0,125 | 2,46 | 2,25 | 2,06 | 1,86 | 1,74 | 1,66 | 1,50 |
| 0,150 | 2,39 | 2,19 | 2,00 | 1,80 | 1,69 | 1,61 | 1,45 |
| 0,175 | 2,33 | 2,13 | 1,95 | 1,75 | 1,64 | 1,57 | 1,41 |
| 0,200 | (slutar ≈0,18; ≈2,31) | 2,08 | 1,90 | 1,71 | 1,60 | 1,53 | 1,38 |

#### s. 371, Tabell 32.4 Formfaktorer för cirkulära axlar — vänster diagram: axel med ansats (avsats), dragning

- Figur: axel med grov diameter D och klen diameter d, övergångsradie ρ (hålkäl). Dragkraft P.
- Nominell spänning: `σ_nom = 4P/(π d²)`
- y-axel: K_t, 1,0 … 3,0 (rutnät 0,1). x-axel: ρ/d, 0 … 0,28 (rutnät 0,02, markerat 0,04; rutnätet slutar vid ≈0,28–0,30).
- Kurvparameter: D/d = 1,01; 1,02; 1,05; 1,10; 1,20; 1,30; 1,50; 2,00 (etiketter "2,00 1,50 1,30 1,20 1,10 1,05 1,02 1,01").
- Kurvornas startpunkter (vänsterände): D/d=1,01: (0,022; 1,55); 1,02: (0,020; 1,79); 1,05: (0,021; 2,09);
  1,10: (0,023; 2,26); 1,20: (0,034; 2,36); 1,30: (0,038; 2,46); 1,50: (0,041; 2,56); 2,00: (0,046; 2,69).

Digitalisering (K_t), osäkerhet ±0,02 (±0,04 vid ρ/d ≤ 0,04):

| ρ/d | 1,01 | 1,02 | 1,05 | 1,10 | 1,20 | 1,30 | 1,50 | 2,00 |
|---|---|---|---|---|---|---|---|---|
| 0,03 | 1,49 | 1,67 | 1,95 | 2,12 | – | – | – | – |
| 0,04 | 1,42 | 1,58 | 1,81 | 1,96 | 2,26 | 2,41 | 2,55 | – |
| 0,05 | 1,36 | 1,50 | 1,70 | 1,85 | 2,09 | 2,21 | 2,37 | 2,57 |
| 0,06 | 1,32 | 1,45 | 1,62 | 1,77 | 1,96 | 2,07 | 2,21 | 2,38 |
| 0,08 | 1,27 | 1,37 | 1,52 | 1,64 | 1,79 | 1,89 | 2,02 | 2,13 |
| 0,10 | 1,23 | 1,32 | 1,46 | 1,56 | 1,68 | 1,77 | 1,88 | 1,99 |
| 0,12 | 1,21 | 1,29 | 1,41 | 1,50 | 1,60 | 1,68 | 1,78 | 1,89 |
| 0,14 | 1,19 | 1,26 | 1,37 | 1,45 | 1,55 | 1,61 | 1,70 | 1,81 |
| 0,16 | 1,17 | 1,24 | 1,34 | 1,41 | 1,50 | 1,57 | 1,65 | 1,74 |
| 0,18 | 1,16 | 1,23 | 1,32 | 1,39 | 1,46 | 1,53 | 1,60 | 1,69 |
| 0,20 | 1,14 | 1,21 | 1,30 | 1,36 | 1,44 | 1,50 | 1,57 | 1,64 |
| 0,22 | 1,14 | 1,20 | 1,30 | 1,35 | 1,41 | 1,47 | 1,53 | 1,61 |
| 0,24 | 1,13 | 1,20 | 1,29 | 1,33 | 1,40 | 1,46 | 1,51 | 1,58 |
| 0,26 | 1,13 | 1,20 | 1,28 | 1,32 | 1,38 | 1,44 | 1,50 | 1,55 |
| 0,28 | 1,13 | 1,21 | 1,27 | 1,31 | 1,37 | 1,44 | 1,49 | 1,54 |

(Kurvorna slutar vid ρ/d ≈ 0,28. 1,02-kurvan ligger nära rutnätslinjen 1,2 för ρ/d ≥ 0,2 — avläsning ±0,02.)

#### s. 371, Tabell 32.4 — höger diagram: axel med ansats, böjning

- Figur: axel D/d med hålkäl ρ, böjmoment M.
- Nominell spänning: `σ_nom = 32M/(π d³)`
- y-axel: K_t, 1,0 … 3,0 (rutnät 0,1). x-axel: ρ/d, 0 … 0,26 (rutnät 0,02, markerat var 0,04 upp till 0,24; kurvorna slutar vid 0,26).
- Kurvparameter: D/d = 1,01; 1,02; 1,05; 1,20; 2,0; 6,0.
- Startpunkter: 1,01 börjar vid ρ/d ≈ 0,005, K_t ≈ 2,1; 1,02 vid ≈0,005, K_t ≈ 2,3; 1,05 vid ≈0,005, K_t ≈ 2,55;
  1,20, 2,0 och 6,0 når K_t = 3,0 (diagrammets topp) vid ρ/d ≈ 0,003–0,012.
- Delvis skugga över vänstra delen av diagrammet.

Digitalisering (K_t), osäkerhet ±0,02 (±0,05 vid ρ/d ≤ 0,04):

| ρ/d | 1,01 | 1,02 | 1,05 | 1,20 | 2,0 | 6,0 |
|---|---|---|---|---|---|---|
| 0,01 | 2,03 | 2,20 | ≈2,39 | ≈2,49 | ≈2,61 | ≈2,70–2,79 |
| 0,02 | 1,84 | 2,00 | 2,20 | 2,35 | 2,49 | 2,60 |
| 0,03 | 1,71 | 1,84 | 2,04 | 2,20 | 2,36 | 2,50 |
| 0,04 | 1,62 | 1,74 | 1,90 | 2,06 | 2,24 | 2,40 |
| 0,06 | 1,50 | 1,59 | 1,71 | 1,86 | 2,03 | 2,19 |
| 0,08 | 1,41 | 1,50 | 1,61 | 1,72 | 1,86 | 2,01 |
| 0,10 | 1,36 | 1,44 | 1,54 | 1,63 | 1,74 | 1,86 |
| 0,12 | 1,31 | 1,39 | 1,48 | 1,55 | 1,65 | 1,75 |
| 0,14 | 1,27 | 1,35 | 1,43 | 1,50 | 1,58 | 1,67 |
| 0,16 | 1,24 | 1,31 | 1,40 | 1,45 | 1,52 | 1,60 |
| 0,18 | 1,22 | 1,29 | 1,36 | 1,42 | 1,48 | 1,55 |
| 0,20 | 1,20 | 1,27 | 1,34 | 1,39 | 1,44 | 1,50 |
| 0,22 | 1,19 | 1,25 | 1,32 | 1,36 | 1,42 | 1,46 |
| 0,24 | 1,18 | 1,23 | 1,30 | 1,34 | 1,38 | 1,42 |
| 0,26 | 1,17 | 1,22 | 1,28 | 1,32 | 1,36 | 1,39 |

---

### Foto 28 — bok s. 372–373: Kap 32 Formfaktorer, Tabell 32.5 och Tabell 32.6 Formfaktorer för cirkulära axlar

Sidhuvuden: s. 372 "KAP 32 FORMFAKTORER" (vänster sidfot "Formelsamling i hållfasthetslära"); s. 373 "32.2 PLATTSTAVAR OCH AXLAR"
(sidfot "HållfasthetsläraKTH"). Rubriker: "Tabell 32.5 Formfaktorer för cirkulära axlar" (s. 372),
"Tabell 32.6 Formfaktorer för cirkulära axlar" (s. 373). Skugga över delar av s. 373.

#### s. 372, Tabell 32.5 — vänster diagram: axel med ansats (avsats), vridning

- Figur: axel D/d med hålkäl ρ, vridande moment M (pilar längs axeln = momentvektor).
- Nominell skjuvspänning: `τ_nom = 16M/(π d³)`; K_t = τ_max/τ_nom.
- y-axel: K_t 1,0 … 3,0 (rutnät 0,1). x-axel: ρ/d 0 … 0,24 (rutnät 0,02; markerat 0,04). Kurvorna slutar vid ρ/d ≈ 0,25.
- Kurvparameter: D/d = 1,10; 1,20; 1,30; 2,00.
- Startpunkter (ρ/d ≈ 0,01): 2,00 → K_t ≈ 2,78; 1,30 → ≈2,5; 1,20 → ≈2,4; 1,10 → ≈1,85.
  Kurvorna 1,20/1,30/2,00 är nästan vertikala och sammanfallande för ρ/d < 0,015.

Digitalisering (K_t), ±0,02 (±0,05 vid ρ/d ≤ 0,03):

| ρ/d | 1,10 | 1,20 | 1,30 | 2,00 |
|---|---|---|---|---|
| 0,02 | 1,63 | 2,02 | 2,15 | 2,30 |
| 0,03 | 1,44 | 1,80 | 1,90 | 1,98 |
| 0,04 | 1,35 | 1,67 | 1,75 | 1,83 |
| 0,05 | ≈1,30 | 1,58 | 1,66 | 1,72 |
| 0,06 | 1,27 | 1,51 | 1,58 | 1,65 |
| 0,08 | 1,23 | 1,40 | 1,47 | 1,54 |
| 0,10 | 1,20 | 1,34 | 1,40 | 1,46 |
| 0,12 | 1,17 | 1,29 | 1,34 | 1,40 |
| 0,14 | 1,15 | 1,25 | 1,30 | 1,36 |
| 0,16 | 1,14 | 1,23 | 1,27 | 1,32 |
| 0,18 | 1,13 | 1,20 | 1,24 | 1,29 |
| 0,20 | 1,12 | 1,18 | 1,22 | 1,27 |
| 0,22 | 1,11 | 1,16 | 1,20 | 1,24 |
| 0,24 | 1,11 | 1,14 | 1,18 | 1,22 |

#### s. 372, Tabell 32.5 — höger diagram: axel med spår (rundat spår, "groove"), dragning

- Figur: axel med diameter D, ringformat spår med botten-diameter d och bottenradie ρ. Dragkraft P.
- Nominell spänning: `σ_nom = 4P/(π d²)`
- y-axel: K_t 1,0 … 3,0 (rutnät 0,1). x-axel: ρ/d 0 … 0,6 (rutnät 0,05; markerat 0,1).
- Kurvparameter: D/d = 1,01; 1,02; 1,05; 1,10; 1,20; ∞.
- Startpunkter: 1,01 börjar vid K_t ≈ 1,97 (ρ/d ≈ 0,02); 1,02 vid K_t ≈ 2,3 (ρ/d ≈ 0,02); 1,05/1,10/1,20/∞ når K_t = 3,0
  vid ρ/d ≈ 0,024/0,036/0,050/0,065.

Brant del, avläst som ρ/d där kurvan skär given K_t (±0,003):

| K_t | 1,01 | 1,02 | 1,05 | 1,10 | 1,20 | ∞ |
|---|---|---|---|---|---|---|
| 1,75 | 0,035 | 0,062 | 0,113 | 0,159 | 0,194 | 0,239 |
| 1,85 | 0,027 | 0,049 | 0,094 | 0,133 | 0,164 | 0,206 |
| 1,95 | 0,021 | 0,038 | 0,078 | 0,110 | 0,140 | 0,178 |
| 2,05 | – | 0,032 | 0,067 | 0,094 | 0,122 | 0,155 |
| 2,15 | – | 0,027 | 0,057 | 0,082 | 0,106 | 0,136 |
| 2,25 | – | 0,023 | 0,051 | 0,072 | 0,096 | 0,122 |
| 2,35 | – | – | 0,045 | 0,064 | 0,087 | 0,111 |
| 2,45 | – | – | 0,040 | 0,057 | 0,079 | 0,101 |
| 2,55 | – | – | 0,035 | 0,052 | 0,071 | 0,092 |
| 2,65 | – | – | 0,031 | 0,047 | 0,065 | 0,085 |
| 2,75 | – | – | 0,028 | 0,042 | 0,059 | 0,077 |
| 2,85 | – | – | 0,026 | 0,039 | 0,052 | 0,071 |
| 2,95 | – | – | 0,025 | 0,037 | 0,051 | 0,066 |

K_t vid jämna ρ/d (±0,02; ±0,04 vid ρ/d = 0,1):

| ρ/d | 1,01 | 1,02 | 1,05 | 1,10 | 1,20 | ∞ |
|---|---|---|---|---|---|---|
| 0,10 | 1,44 | 1,59 | 1,82 | 2,01 | 2,22 | 2,47 |
| 0,15 | 1,35 | 1,48 | 1,63 | 1,78 | 1,91 | 2,08 |
| 0,20 | 1,29 | 1,40 | 1,53 | 1,64 | 1,73 | 1,87 |
| 0,25 | 1,26 | 1,35 | 1,46 | 1,55 | 1,62 | 1,72 |
| 0,30 | 1,23 | 1,31 | 1,41 | 1,48 | 1,54 | 1,62 |
| 0,35 | 1,22 | 1,29 | 1,37 | 1,43 | 1,48 | 1,55 |
| 0,40 | ≈1,20 | 1,26 | 1,34 | 1,38 | 1,43 | 1,49 |
| 0,45 | 1,19 | 1,25 | 1,31 | 1,35 | 1,39 | 1,44 |
| 0,50 | 1,18 | 1,23 | 1,29 | 1,32 | 1,36 | 1,40 |
| 0,55 | 1,17 | 1,22 | 1,27 | 1,31 | 1,33 | 1,37 |
| 0,60 | 1,17 | 1,21 | 1,26 | 1,28 | 1,31 | 1,34 |

#### s. 373, Tabell 32.6 — vänster diagram: axel med spår, böjning

- Figur: axel D med spår (bottendiameter d, radie ρ), böjmoment M.
- Nominell spänning: `σ_nom = 32M/(π d³)`
- y-axel: K_t 1,0 … 3,0 (rutnät 0,1). x-axel: ρ/d 0 … 0,6 (rutnät 0,05; markerat 0,1).
- Kurvparameter: D/d = 1,01; 1,02; 1,05; 1,20; ∞.
- Startpunkter: 1,01 börjar vid K_t ≈ 1,93 (ρ/d ≈ 0,024); 1,02 vid K_t ≈ 2,25 (ρ/d ≈ 0,023);
  1,05/1,20/∞ når K_t = 3,0 vid ρ/d ≈ 0,020/0,032/0,044.

Brant del, ρ/d vid given K_t (±0,003):

| K_t | 1,01 | 1,02 | 1,05 | 1,20 | ∞ |
|---|---|---|---|---|---|
| 1,75 | 0,034 | 0,056 | 0,094 | 0,127 | 0,150 |
| 1,85 | 0,027 | 0,047 | 0,077 | 0,106 | 0,128 |
| 1,95 | ≈0,024 (start) | 0,038 | 0,065 | 0,091 | 0,111 |
| 2,05 | – | 0,032 | 0,055 | 0,079 | 0,098 |
| 2,15 | – | 0,027 | 0,049 | 0,069 | 0,087 |
| 2,25 | – | ≈0,023 (start) | 0,042 | 0,062 | 0,078 |
| 2,35 | – | – | 0,036 | 0,053 | 0,070 |
| 2,45 | – | – | 0,032 | 0,048 | 0,063 |
| 2,55 | – | – | 0,028 | 0,044 | 0,057 |
| 2,65 | – | – | 0,025 | 0,039 | 0,051 |
| 2,75 | – | – | 0,024 | 0,036 | 0,047 |
| 2,85 | – | – | 0,021 | 0,033 | 0,044 |
| 2,95 | – | – | 0,020 | 0,032 | 0,044 |

K_t vid jämna ρ/d (±0,02; ±0,03 vid ρ/d ≤ 0,15):

| ρ/d | 1,01 | 1,02 | 1,05 | 1,20 | ∞ |
|---|---|---|---|---|---|
| 0,10 | 1,40 | 1,53 | 1,72 | 1,89 | 2,04 |
| 0,15 | 1,32 | 1,41 | 1,55 | 1,66 | 1,75 |
| 0,20 | 1,27 | 1,34 | 1,44 | 1,53 | 1,59 |
| 0,25 | 1,24 | 1,29 | 1,38 | 1,45 | 1,48 |
| 0,30 | 1,21 | 1,25 | 1,33 | 1,39 | 1,41 |
| 0,35 | 1,19 | 1,23 | 1,29 | 1,34 | 1,36 |
| 0,40 | 1,17 | 1,20 | 1,27 | 1,30 | 1,32 |
| 0,45 | 1,16 | 1,19 | 1,24 | 1,28 | 1,30 |
| 0,50 | 1,15 | 1,17 | 1,22 | 1,25 | 1,27 |
| 0,55 | 1,14 | 1,16 | 1,20 | 1,24 | 1,24 |
| 0,60 | 1,13 | 1,15 | 1,19 | 1,22 | 1,23 |

(1,20 och ∞ ligger mycket nära varandra för ρ/d ≥ 0,5 och slutar i nästan samma punkt.)

#### s. 373, Tabell 32.6 — höger diagram: axel med spår, vridning

- Figur: axel D med spår (d, ρ), vridmoment M.
- Nominell skjuvspänning: `τ_nom = 16M/(π d³)`
- y-axel: K_t 1,0 … 3,0 (rutnät 0,1). x-axel: ρ/d 0 … 0,6 (rutnät 0,05; markerat 0,1).
- Kurvparameter: D/d = 1,01; 1,05; 1,20; ∞.
- Startpunkter: 1,01 börjar vid K_t ≈ 1,5 (ρ/d ≈ 0,02); 1,05 vid K_t ≈ 1,86 (ρ/d ≈ 0,019);
  1,20 och ∞ sammanfaller i princip för K_t > 1,9 och går nästan vertikalt upp till K_t = 3,0 vid ρ/d ≈ 0,013.
- Delvis skugga över diagrammet.

Brant del, ρ/d vid given K_t (±0,003):

| K_t | 1,05 | 1,20 | ∞ |
|---|---|---|---|
| 1,55 | 0,048 | 0,075 | 0,093 |
| 1,65 | 0,035 | 0,058 | 0,073 |
| 1,75 | 0,026 | 0,049 | 0,057 |
| 1,85 | 0,019 (start) | 0,038 | 0,048 |
| 1,95 | – | 0,036 (1,20 ≈ ∞) | 0,036 |
| 2,05 | – | 0,029 | 0,029 |
| 2,15 | – | 0,024 | 0,024 |
| 2,25 | – | 0,020 | 0,020 |
| 2,35 | – | 0,017 | 0,017 |
| 2,45 | – | 0,015 | 0,015 |
| 2,55–2,95 | – | ≈0,013–0,014 | ≈0,013–0,014 |

K_t vid jämna ρ/d (±0,02; ±0,04 vid ρ/d = 0,05):

| ρ/d | 1,01 | 1,05 | 1,20 | ∞ |
|---|---|---|---|---|
| 0,05 | 1,29 | 1,53 | 1,73 | 1,83 |
| 0,10 | 1,20 | 1,35 | 1,45 | 1,52 |
| 0,15 | 1,16 | 1,27 | 1,33 | 1,39 |
| 0,20 | 1,13 | 1,23 | 1,27 | 1,31 |
| 0,25 | 1,11 | 1,20 | 1,23 | 1,26 |
| 0,30 | 1,10 | 1,17 | 1,20 | 1,23 |
| 0,35 | 1,09 | 1,15 | 1,18 | 1,20 |
| 0,40 | 1,08 | 1,14 | 1,16 | 1,18 |
| 0,45 | 1,08 | 1,13 | 1,15 | 1,16 |
| 0,50 | 1,07 | 1,12 | 1,13 | 1,14 |
| 0,55 | 1,07 | ≈1,11 | ≈1,12 | ≈1,13 |
| 0,60 | 1,07 | ≈1,11 | ≈1,12 | ≈1,13 |

(För ρ/d ≥ 0,5 smälter 1,05/1,20/∞ ihop till ett band, K_t ≈ 1,11–1,14.)

---

### Foto 29 — bok s. 374–375: Kap 32 Formfaktorer, Tabell 32.7 Formfaktorer för cirkulära axlar (tvärhål, kilspår); 32.2 Plattstavar och axlar, Tabell 32.8 Formfaktorer för cirkulära, elliptiska och sfäriska hål

Sidhuvuden: s. 374 "KAP 32 FORMFAKTORER" (sidfot "Formelsamling i hållfasthetslära"), s. 375 "32.2 PLATTSTAVAR OCH AXLAR"
(sidfot "HållfasthetsläraKTH"). Diagrammen på s. 374 är tryckta liggande (vridna 90°). Handskrivna blyertsanteckningar
(användarens): "σ_n" vid d/D-axeln, och "σ_A/n = tillåten" i vänstermarginalen — ej del av boktexten.

#### s. 374, Tabell 32.7 — övre diagram: axel med tvärgående hål (radiellt genomgående hål), böjning och vridning

- Figur: axel med diameter D, tvärhål med diameter d; belastning böjmoment M_b och vridmoment M_v.
- Nominella spänningar (nettotvärsnitt, approximativt):
  - böjning: `σ_nom ≈ M_b / (πD³/32 − dD²/6)`
  - vridning: `τ_nom ≈ M_v / (πD³/16 − dD²/6)`
- Axlar: K_t 1,0 … 3,0 (rutnät var 0,2); d/D 0 … 0,28 (rutnät var 0,04). Två kurvor: "(böjning)" och "(vridning)".
- Kurvorna sträcker sig till d/D ≈ 0,29–0,30.

Digitalisering (K_t), ±0,02:

| d/D | böjning | vridning |
|---|---|---|
| 0    | 3,00 | 2,00 |
| 0,02 | 2,72 | 1,90 |
| 0,04 | 2,53 | 1,82 |
| 0,06 | 2,42 | 1,75 |
| 0,08 | 2,34 | 1,69 |
| 0,10 | 2,27 | 1,65 |
| 0,12 | 2,20 | 1,62 |
| 0,14 | 2,16 | 1,58 |
| 0,16 | 2,11 | 1,55 |
| 0,18 | 2,07 | 1,53 |
| 0,20 | 2,03 | 1,50 |
| 0,22 | 2,00 | 1,48 |
| 0,24 | 1,97 | 1,46 |
| 0,26 | 1,94 | 1,44 |
| 0,28 | 1,93 | 1,42 |
| 0,30 | ≈1,91 | ≈1,41 |

#### s. 374, Tabell 32.7 — nedre diagram: axel med kilspår, vridning

- Figur: axel med diameter d, kilspår med bredd d/4 (måttet "d/4") och hörnradie ρ i spårbotten; måttet 7d/8 anges
  från kilspårets botten till motsatt sida av axeln, dvs. spårdjup = d/8.
- Nominell skjuvspänning: `τ_nom = 16M_v/(π d³)`
- Axlar: K_t 1,0 … 4,2 (rutnät var 0,4: 1,0; 1,4; 1,8; 2,2; 2,6; 3,0; 3,4; 3,8; 4,2); ρ/d 0 … 0,14 (rutnät 0,02; markerat 0,02 … 0,12).
- En kurva. Startar vid ρ/d ≈ 0,007 med K_t ≈ 4,0, går nästan vertikalt ned till K_t ≈ 3,4 (ρ/d ≈ 0,009) och planar
  sedan ut mot K_t ≈ 2,0.

Digitalisering (K_t), ±0,03 (±0,1 för ρ/d < 0,012):

| ρ/d | 0,007 | 0,0086 | 0,010 | 0,0125 | 0,015 | 0,02 | 0,025 | 0,03 | 0,035 | 0,04 | 0,045 | 0,05 | 0,06 | 0,07 | 0,08 | 0,09 | 0,10 | 0,11 | 0,12 | 0,14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| K_t | ≈4,0→3,6 | 3,40 | 3,20 | 3,04 | 2,90 | 2,70 | 2,55 | 2,45 | 2,37 | 2,31 | 2,26 | 2,21 | 2,15 | 2,10 | 2,07 | 2,04 | 2,03 | 2,02 | 2,02 | 2,01 |

#### s. 375, Tabell 32.8 Formfaktorer för cirkulära, elliptiska och sfäriska hål
Rubrik: "Tabell 32.8 Formfaktorer för cirkulära elliptiska och sfäriska hål. (Uttryck innehållande ν har beräknats för ν = 0,3"

**Cirkulärt hål, enaxlig belastning** (oändlig platta, dragspänning σ_∞ i x-led, vinkeln θ mätt från lastriktningen).
Plant spänningstillstånd och plant deformationstillstånd:

`σ_θ(θ)/σ_∞ = 1 − 2cos2θ = { −1 för θ = 0 ; 3 för θ = π/2 }`

**Cirkulärt hål, tvåaxlig belastning** (lika dragspänning σ_∞ i båda riktningarna):

| | Plant spänningstillstånd | Plant deformationstillstånd |
|---|---|---|
| (σ_θ)_max / σ_∞ | 2 | 2 |
| (ε_θ)_max / ε_∞ | 2/(1−ν) ≈ 2,9 | 2(1−ν)/(1−2ν) ≈ 3,3 |

**Elliptiskt hål, enaxlig belastning** (halvaxlar a (x-led) och b (y-led); last σ_∞ i riktning som bildar vinkeln φ med x-axeln).
Plant spänningstillstånd och plant deformationstillstånd:

`σ_θ(x₁,y₁)/σ_∞ = [1 − m² + 2m·cos2φ − 2cos2(θ+φ)] / [1 + m² − 2m·cos2θ]`

där `m = (a−b)/(a+b)` och `x₁ = a·cosθ, y₁ = b·sinθ` är en punkt på hålranden.

Speciellt för φ = 0 (last längs a-axeln) är
`σ_θ1/σ_∞ = 1 + 2b/a` (punkt 1 = änden av b-axeln, dvs. hålranden vinkelrätt mot lasten) och `σ_θ2/σ_∞ = −1` (punkt 2 = änden av a-axeln).

**Sfäriskt hål**: "För sfäriskt hål i helrymd utsatt för enaxligt spänningstillstånd på stort avstånd ges
spänningskoncentrationsfaktorn enligt kapitel 10 av"

`σ_max = σ_∞ · 3(9−5ν) / (2(7−5ν)) ≈ 2,045 σ_∞` för ν = 0,3.

---

### Foto 30 — bok s. 377 (+ högerkant av s. 376): 32.3 Formfaktor enl. Neuber, Tabell 32.9 Formfaktor enligt Neuber

Sidhuvud: "32.3 FORMFAKTOR ENL. NEUBER 377"; sidfot "HållfasthetsläraKTH".

**Textfragment från s. 376** (bara högerkanten syns, radbörjan avskuren):
"…skattade formfaktorer enligt" / "…ändlig" / "…h t → ∞" / "…ande interpolationsansats" / ekvationsnummer **(32.2)** (själva
formeln syns ej) / "…mmen, Tabell 32.10, … som i brist på bättre … ing med betryggande" / rubrikslut "…m" /
"… = 95 mm. Belast-" / "…lan **b** till vänster" / "…värdet på ordina-" / "…trum i origo och" / "…ch r = 25 mm." /
"… på skala **b** till" / "… konstruktio-" / "…, som svarar" / "… på kurva 2" / "… svarar mot". [resten oläsligt/utanför bild]
(Sammanhang: Neubers metod — formfaktorn för grunda kälor (t→0) och djupa kälor (t→∞) läses ur nomogrammet
Tabell 32.10 och kombineras med en interpolationsformel (32.2); ett räkneexempel med mått 95 mm och r = 25 mm följer.)

**Tabell 32.9 Formfaktor enligt Neuber** — "D = Dragning, B = Böjning, S = Skjuvning, V = Vridning"

Kolumner: Kälform | Last | Nominell spänning | Nomogram 1: skala (för √(t/ρ)) och kurva (för √(a/ρ)) | Nomogram 2: kurva (för √(r/ρ)).

| Nr | Kälform (beskrivning av figur) | Last | Nominell spänning | Nomogram 1, skala (√(t/ρ)) | Nomogram 1, kurva (√(a/ρ)) | Nomogram 2, kurva (√(r/ρ)) |
|---|---|---|---|---|---|---|
| (1) | Platt stång (tjocklek d) med dubbelsidiga yttre kälor: nettobredd 2a, käldjup t, kälradie ρ; last P och M_b | D. | P/(2ad) | b | 1 | – |
| (1) | 〃 | B. | 3M_b/(2a²d) | b | 2 | – |
| (2) | Platt stång (tjocklek d) med enkelsidig yttre käl: mått 2a (nettobredd), käldjup t, kälradie ρ, "a" markerat från stångens nedre kant till mittlinjen; last P och M_b | D. | P/(2ad) | b | 3 | – |
| (2) | 〃 | B. | 3M_b/(2a²d) | b | 4 | – |
| (3) | Platt stång (tjocklek d, total bredd 2b) med inre hål/avlångt hål (halvhöjd t, ändradie ρ) i mitten; ligament a på var sida; last P och M_b | D. | P/(2ad) | b | 5 | – |
| (3) | 〃 | B. | 3M_b·t/(2d(b³ − t³)) | a | 5 | – |
| (4) | Rund stång med runtomgående yttre spår: nettoradie a, spårdjup t, spårradie ρ; ν = 0,3; last P, M_b, T (tvärkraft), M_v | D. | P/(πa²) | b | 6 | – |
| (4) | 〃 | B. | 4M_b/(πa³) | b | 7 | – |
| (4) | 〃 | S. | 1,23T/(πa²) | a | 8 | – |
| (4) | 〃 | V. | 2M_v/(πa³) | a | 9 | – |
| (5) | Rör (ytterradie i spårbotten r, innerradie c, 2c = innerdiameter) med runtomgående yttre spår: väggtjocklek i spårbotten a, spårdjup t, radie ρ; a + c = r; ν = 0,3; last P, M_b, T, M_v | D. | P/(π(r² − c²)) | b | 5 | 1 |
| (5) | 〃 | B. | 4M_b·r/(π(r⁴ − c⁴)) | b | 5 | 2 |
| (5) | 〃 | S. | (1,23r² + 2,77c²)T/(π(r⁴ − c⁴)) | a | 10 | 3 |
| (5) | 〃 | V. | 2M_v·r/(π(r⁴ − c⁴)) | a | 10 | 4 |

Användning (enl. tabellen): Nomogrammet (Tabell 32.10, ej med på fotot) har skalor a och b för √(t/ρ) samt numrerade kurvor
1–10 för √(a/ρ) (nomogram 1) och kurvor 1–4 för √(r/ρ) (nomogram 2, endast för fall 5). "-" = används ej.

---

### Foto 31 — bok s. 386–387: Kap 33 Materialtabeller, Tabell 33.1 Materialtabell för kolstål, stållegeringar och stålgjutgods (+ "Tabell 33.1 Materialtabell fortsättning")

Sidhuvuden: s. 386 "KAP 33 MATERIALTABELLER" (sidfot "Formelsamling i hållfasthetslära"); s. 387 (sidfot "HållfasthetsläraKTH").
Handskrivna anteckningar (användarens, ej boktext): blått "DRAG" över σ_u/σ_up, "BÖJ" över σ_ur/σ_ub, "VRID" över τ_uv/τ_uvp;
blyerts "σ_s" vid R_p0.2 och "σ_B"/"σ_br" vid R_m.

Grupper (vänstermarginal): rad 1–8 **Kolstål**, rad 9–20 **Legerade stål**, rad 21–23 **Gjutstål**.
Tomma celler = inget värde angivet i boken ("–"). Intervall som i boken står på två rader (t.ex. 360 över 460) skrivs "360–460".

#### Del 1 (s. 386): Beteckning, tillstånd, användning, fysikaliska data, moduler

Kolumner: ρ [kg/m³], α [10⁻⁶/°C] (längdutvidgning), λ [W/m°C] (värmeledningsförmåga), c_p [Ws/kg°C] (spec. värme), E [GPa], ν.

| Nr | Beteckning (SIS; EN) | Tillstånd | Exempel på användning | ρ | α | λ | c_p | E | ν |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 141312-00 (S235J0(+U)) | obehandlat | Allm. konstrukt.-stål spec. f svetsning. Ersätter 1311. | 7850 | 12 | 55 | 460 | 206 | 0,3 |
| 2 | 141330-01 (P235GH(+N)) | normaliserat | Tryckkärl | 7850 | – | – | – | 206 | 0,3 |
| 3 | 141410-10 (S275J2(+U)) | obehandlat | Armering | 7810 | 11 | – | – | 205 | 0,3 |
| 4 | 141450-1 (C22(+N)) | normaliserat | Maskinkonstr., axlar m.m. | 7810 | – | – | – | 205 | 0,3 |
| 5 | 141510-00 (C35(+U)) | obehandlat | Maskinstativ, broar, byggnadskonstr. | 7790 | – | – | – | 205 | 0,3 |
| 6 | 141550-01 (E295(+N)) | normaliserat | Maskinkonstr., axlar m.m. | 7790 | – | – | – | 205 | 0,3 |
| 7 | 141650-01 (E335(+N)) | normaliserat | Axlar, högre krav | 7780 | 11 | – | – | 206 | 0,3 |
| 8 | 141650 (C45(+QT)) | seghärdat | Kilar, bultar | 7780 | – | – | – | 206 | 0,3 |
| 9 | 142090-3 (56Si7(+QT)) | härdat | Blad-, skruvfjädrar | 7670 | – | – | – | 205 | 0,3 |
| 10 | Domex640XP (S355JR(+CR)) | process-styrt valsat | Kallformningsstål. Mikroleg. bainitiskt | 7840 | 12 | 47 | 460 | 206 | 0,3 |
| 11 | 142216-04 (13CrMo4-5(+A)) | avspänningsglödgat | Tryckkärl | 7880 | 12,5 | 40 | 500 | 206 | 0,3 |
| 12 | 142225-00 (25CrMo4(+U)) | obehandlat | 12–18: Seghärdningsstål | 7800 | 11,1 | 42 | – | 206 | 0,3 |
| 13 | 142225-01 (25CrMo4(+N)) | normaliserat | 12–18: Detaljer till ångarmatur, turbiner, förbränningsmotorer, t.ex. kompressorskivor. 13: Lämpligt för svetsning | 7800 | 11,1 | 42 | – | 206 | 0,3 |
| 14 | 142225-02 (25CrMo4(+A)) | mjukglödgat | (se 12–18) | 7800 | 11,1 | 42 | – | 206 | 0,3 |
| 15 | 142225-03 (25CrMo4(+QT)) | seghärdat | (se 12–18) | 7800 | 11,1 | 42 | – | 206 | 0,3 |
| 16 | 142225-04 (25CrMo4(+QT)) | seghärdat | (se 12–18) | 7800 | 11,1 | 42 | – | 206 | 0,3 |
| 17 | 142225-05 (25CrMo4(+QT)) | seghärdat | (se 12–18) | 7800 | 11,1 | 42 | – | 206 | 0,3 |
| 18 | 142225-07 (25CrMo4(+QT)) | seghärdat | (se 12–18) | 7800 | 11,1 | 42 | – | 206 | 0,3 |
| 19 | AISI-H13 (X40CrMoV5-1) | härdat (+QL) | Verktygsstål, varmarbets-, konstr.stål | – | – | – | – | – | – |
| 20 | 142534-5 (–) | härdat | Vevaxlar, vevstakar, kugghjul | 7810 | – | – | – | 205 | 0,29 |
| 21 | 141306-2 (GS200(+A)) | glödgat | Varmhållfasta konstruktioner, spec. svetsade. | 7790 | 11,1 | 56 | 500 | 206 | 0,27 |
| 22 | 141505 (G28Mn6(+U)) | gjutet | Kugghjul, skruvstycken m.m. | 7790 | 11,1 | 55 | 500 | 211 | 0,29 |
| 23 | 141505-2 (G28Mn6(+QT)) | glödgat | dito (högre krav) | 7790 | 11,1 | 55 | 500 | 211 | 0,29 |

#### Del 2 (s. 387): "Tabell 33.1 Materialtabell fortsättning" — hårdhet, slagseghet, dragprov, böj-/vridprov, utmattningsprov

Kolumner: Hårdhet [HB] | Slagseghet KCU [MN/m] | **Dragprov:** R_p0.2 [MPa], R_m [MPa], A₁₀ [%], A₅ [%], Z [%] |
**Böj-, Vridprov:** R_eb [MPa] (sträckgräns böjning), τ_sv [MPa] (sträckgräns vridning) |
**Utmattningsprov:** σ_u [MPa] (växlande drag/tryck), σ_up [MPa] (pulserande drag), σ_ur/σ_ub [MPa] (roterande/växlande böjning),
σ_ubp [MPa] (pulserande böjning), τ_uv [MPa] (växlande vridning), τ_uvp [MPa] (pulserande vridning).
(Notation: "±110" = amplitud vid medelspänning 0; "110±110" = medelspänning ± amplitud, dvs. pulserande 0→220.)

| Nr | HB | KCU | R_p0.2 | R_m | A₁₀ | A₅ | Z | R_eb | τ_sv | σ_u | σ_up | σ_ur/σ_ub | σ_ubp | τ_uv | τ_uvp |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 120 | – | >240 | 360–460 | – | >25 | 70 | 260 | 140 | ±110 | 110±110 | ±170 | 150±150 | ±100 | 100±100 |
| 2 | – | – | >220 | 360–440 | – | >26 | – | – | – | – | – | – | – | – | – |
| 3 | – | – | >250 | 430 | >20 | – | – | – | – | ±180 | – | ±230 | – | – | – |
| 4 | 120–150 | – | >250 | 430–510 | – | >24 | – | 290 | 160 | ±140 | 130±130 | ±190 | 170±170 | ±120 | 120±120 |
| 5 | – | – | >320 | 510–640 | 18 | >21 | – | – | – | ±230 | – | – | – | – | – |
| 6 | 140–180 | – | >270 | 490–590 | 18 | >22 | 60 | 360 | 190 | ±180 | 160±160 | ±240 | 210±210 | ±140 | 140±140 |
| 7 | 170–210 | – | >310 | 590–690 | 16 | >18 | 40 | 390 | 220 | ±200 | 180±180 | ±270 | 240±240 | ±150 | 150±150 |
| 8 | 225 | – | 550 | 860 | 9 | 12 | 52 | 610 | – | – | – | ±460 | – | – | – |
| 9 | 380–440 | – | σ₀,₂ >1130 | 1270–1470 | – | >8 | – | – | – | – | – | – | – | – | – |
| 10 | 220 | >27 J vid −40° | >640 | ~740 | – | >12 | – | – | – | – | 225±225 | – | – | – | – |
| 11 | 170 | – | >270 | 430–560 | – | >22 | – | – | – | – | – | – | – | – | – |
| 12 | – | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 13 | 180–260 | 0,6 | >410 | 640–830 | >11 | >14 | 50 | – | – | – | – | – | – | – | – |
| 14 | <210 | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| 15 | 210–260 | 0,8 | >490 | 690–830 | – | >17 | >60 | – | – | – | – | ±350 | – | – | – |
| 16 | 240–290 | 0,8 | >590 | 790–930 | 9 | >11 | >55 | – | – | – | – | ±410 | – | – | – |
| 17 | 270–310 | 0,7 | >690 | 880–1080 | 8 | >10 | >55 | – | – | – | – | ±460 | – | – | – |
| 18 | 310–390 | – | >880 | 1080–1270 | – | >8 | – | – | – | – | – | – | – | – | – |
| 19 | HRC 45 / HRC 52 | 2,5–4 | 1300 / 1550 | 1450 / 1850 | – | 12 / 10 | 55 / 45 | – | – | – | – | – | – | – | – |
| 20 | 440–510 | 0,5 | >1180 | >1470 | – | >8 | >25 | – | – | – | – | ±620 | – | – | – |
| 21 | 115–155 | KV 30 | >220 | >400 | – | >25 | >45 | – | – | ±180 | – | – | – | – | – |
| 22 | 120 | – | 190 | 460 | – | 21 | 33 | – | – | ±180 | – | ±190 | – | – | – |
| 23 | 140–180 | – | >250 | >490 | – | >18 | 51 | – | – | ±220 | – | ±240 | – | – | – |

Anmärkningar om avläsningen: Raderna på s. 387 är krökta (bokuppslag) och hårdhetskolumnen ligger i fotots fals; kolumn- och
radtillhörighet har kontrollerats genom att följa tabellinjerna i högupplöst bild. Rad 19 (AISI-H13) har två värdeuppsättningar
(övre rad: HRC 45-tillstånd, undre rad: HRC 52-tillstånd). Rad 12 (142225-00, obehandlat) och rad 14 (mjukglödgat, endast HB <210)
saknar mekaniska data. Exempel: **141550 (E295, rad 6)**: R_p0.2 > 270, R_m 490–590, σ_u = ±180, σ_ub = ±240, τ_uv = ±140 MPa;
**141650-01 (E335, rad 7)**: R_p0.2 > 310, R_m 590–690, σ_u = ±200, σ_up = 180±180, σ_ub = ±270, σ_ubp = 240±240, τ_uv = ±150, τ_uvp = 150±150 MPa.

---

### Foto 32 — bok s. 402–403: Kap 33 Materialtabeller, Tabell 33.6 Brottseghets- och spricktillväxtdata

Sidhuvuden: s. 402 "KAP 33 MATERIALTABELLER", s. 403 (sidfot "HållfasthetsläraK…"). Kolumnrubriken K_Ic är inringad med
handritade prickar (användarens markering).

Kolumner: Nr | Material (enligt SIS och EN) | Karakteriserande data (sammansättning i vikt-%, värmebehandling) |
**Data vid rumstemperatur:** R_e [MNm⁻²], R_m [MNm⁻²], Hårdhet | **Brottseghet:** K_Ic [MNm⁻³ᐟ²], T [°C] (provtemperatur) |
**Spricktillväxt:** n, C [10⁻¹²] (Paris lag da/dN = C·ΔKⁿ) | ΔK_c6, ΔK_c7, ΔK_c8 [MNm⁻³ᐟ²] | Anmärkning.
(ΔK_c6/c7/c8 tolkas som ΔK vid da/dN = 10⁻⁶, 10⁻⁷, 10⁻⁸ m/cykel — boken definierar det ej på detta uppslag.)
Flera värden i en cell (på separata rader) anges med "/" i samma ordning som i boken.

| Nr | Material | Karakteriserande data | R_e | R_m | Hårdhet | K_Ic | T [°C] | n | C/10⁻¹² | ΔK_c6 | ΔK_c7 | ΔK_c8 | Anmärkning |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ASP 30 (–) | 1,23C 0,95Si 0,37Mn 4,10Cr 5,0Mo 6,3W 8,2Co 3,14V; 1220 °C; 540 °C/3×60 min | – | – | H_RC 69 | 9 | 20 | – | – | – | – | – | Pulvermetallurgiskt framställt snabbstål |
| 2 | SIS 2140 (–) | 0,90C 1,16Mn 0,50Cr 0,49W 0,10V; 800 °C; 200 °C/2×60 min | – | – | H_RC 61 | 20 | 20 | – | – | – | – | – | Verktygsstål |
| 3 | SIS 2309 (–) | 0,25C 11,8Cr 1,04Mo 0,53Ni 0,33V; 1050 °C; anlöpt 550 °C / 650 °C / 750 °C | 1240 / 940 / 660 | – | H_V 470 / 340 / 265 | 48 / – / – | 20 | 2,8 / 2,8 / 2,8 | 9,77 / 9,77 / 9,77 | 61 | 27 | 11,9 | 12% Cr-stål |
| 4 | Domex 450 (–) | 0,15C 0,50Si 1,27Mn 0,20Cr 0,63Ni 0,73Cu 0,14V normaliserat avspänningsglödgat vid 580 °C | 480 | – | – | 75 / 40 / 35 | −20 / −60 / −100 | – | – | – | – | – | Tryckkärlsstål |
| 5 | Ox 600 (–) | 0,15C 0,37Si 1,29Mn 0,60Cr 0,90Ni 0,90Va 0,70Cu 0,28Al 0,03Nb 0,06N; 920 °C; 660 °C/80 min | 490 | – | – | 35 / 60 | −110 / −80 | – | – | – | – | – | Konstruktionsstål |
| 6 | SIS 1656-5 (–) | – | 1420 | 1700 | – | 31 | – | – | – | – | – | – | – |
| 7 | Domex 400 (–) | 0,19C 0,52Si 1,60Mn 0,16P 0,13S 0,013N 0,02Cr 0,01Ni 0,16Cu 0,075Al 0,026Nb | 464 | 623 | – | 35 / 45 | −120 / −100 | 3,1 | 2,33 | 65,6 | 31,2 | 14,8 | – |
| 8 | OX 802 (–) | 0,12C 0,37Si 1,34Mn 0,013P 0,007S 0,064Mo 0,08Cu 0,04Al 0,035Nb 0,003B | 800 | 836 | – | 200 | 20 | – | – | – | – | – | – |
| 9 | A-533B (20 MnMoNi 4-5(+QT)) | 0,24C 0,22Si 1,42Mn 0,01P 0,0175S 0,70Ni 0,50Mo | 770 / 650 / 580 / 550 / 520 / 510 / 500 / 500 | "Data vid temp. T": – / – / – / – / – / 680 / 660 / 640 / (630) | – | 41 / 44 / 47 / 53 / 61 / 81 / 114 / 157 | −155 / −130 / −100 / −70 / −45 / −20 / 0 / 10 | 2,1 | 75 | – | – | – | Reaktorstål, anl. 660 °C, avsp. 620 °C |
| 10 | A-533B (20 MnMoNi 4-5(+QT)) Svetsgods | 0,12C 0,23Si 1,35Mn 0,014P 0,012S 0,65Ni 0,52Mo 0,25Cu | 660 / 580 / 520 | 730 / 680 / 630 | – | 50 / 59 / 74 | −130 / −100 / −70 | – | – | – | – | – | avsp. 620 °C |
| 11 | AISI 4340 (34CrNiMo6(+QT)) | 0,40C 0,70Mn 0,30Si 1,75Ni 0,80Cr 0,25Mo; 830 °C; 425 °C/240 min | 1500 | 1830 | – | 50 / 33 / 16 | 100 / 0 / −75 | 3,17 / 3,17 | 7,24 / 7,24 | 41,8 | 20,2 | 9,8 | Konstruktionsstål |
| 12 | A514 (S700MC) | 0,17C 0,015Si 0,89Mn 0,84Ni 0,30Cu 0,52Cr 0,42Mo 0,04V; 930 °C; 650 °C | 690 | 830 | H_RC 35 | 125 / 66 / 38 | −50 / −100 / −200 | 2,26 (Se anm.) | 51,2 (Se anm.) | 79 | 28,6 | 10,3 | Konstruktionsstål; ΔK < 30 MNm⁻³ᐟ² |
| 13 | Al-leg 7075-T651 (AW-7075(+T651)) | 5,5Zn 2,5Mg 1,5Cu 0,3Cr | 525 | – | – | ca. 27 | 20 | – | – | – | – | – | – |
| 14 | Al-leg 7075-T6 (AW-7075(+T651)) | 5,5Zn 2,5Mg 1,5Cu 0,3Cr | 620 | – | – | 36 | 20 | 3,89 | 11,2 | 18,7 | 10,4 | 5,74 | – |
| 15 | Al-leg 2025-T3 (AW-2024 (+T3)) | 4,5Cu 1,5Mg 0,6Mn 0,5Si | 350 | – | – | ca. 24 | 20 | 4,0 | 3,09 | 23,8 | 13,4 | 7,54 | – |
| 16 | Titan | – | – | – | – | – | – | 2,3 | 316 | 33,3 | 7,64 | – | E = 10⁵ MNm⁻² |
| 17 | Gjutjärn SIS 140727 (GJS-500-7) | 3,7C 2,4Si 0,4Mn | 360 | 560 | H_B 177 | 70 / 65 / 60 / 50 | 0 / −20 / −40 / −60 | 6,7 | 8,51×10⁻⁶ (skrivet vertikalt i cellen) | – | – | – | Kontraktion Z = 7% |
| 18 | Ferritiskt gjutjärn | 3,8C 2,4Si 0,48Mn | 620 | 800 | H_B 300 | 50 / 45 / 35 / 30 | 55 / 20 / 0 / −30 | 3,0 | 15,1 | – | – | – | Kontraktion Z = 0% |

Anmärkningar om avläsningen:
- Rad 9: R_m-kolumnen har texten "Data vid temp. T" i de fyra översta raderna, därefter 680, 660, 640 och ett femte värde 630
  på en extra rad (fler R_m- än R_e-värden längst ned). R_e och K_Ic/T hör ihop radvis (8 temperaturer).
- Rad 15/16: Raden "2,3 | 316 | 33,3 | 7,64 | E = 10⁵ MNm⁻²" ligger i en egen delrad direkt ovanför "16 Titan" (avgränsad med
  egen linje i spricktillväxtkolumnerna). Eftersom E = 10⁵ MNm⁻² ≈ 100 GPa stämmer med titan tillskrivs den rad 16 (Titan);
  den kan formellt även läsas som en andra delrad till rad 15.
- Rad 17: n = 6,7 och C = 8,51×10⁻⁶ står i höjd med gränsen mellan rad 16 och 17; tillskrivs rad 17 (gjutjärn) eftersom de
  står i samma linje som K_Ic = 70 / T = 0.
- I rad 1–2 anges hårdheten som H_RC, rad 3 som H_V, rad 12 som H_RC och rad 17–18 som H_B.



---

