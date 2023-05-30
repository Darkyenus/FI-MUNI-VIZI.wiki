# Formátování
Markdown byl importován z Hackmd, které podporuje trochu jiný subset markdownu, takže některé věci je potřeba opravit.
Sekce ohraničené `:::` github nepodporuje: smazat a nahradit hierarchií nadpisů.
Github podrpouje [Mathjax](https://github.blog/2022-05-19-math-support-in-markdown/), ale trochu jinak než hackmd: `$$` bloky musí být na vlastní řádce a před blokem a za blokem musí být prázdný řádek.

# [Otázky VIZI](https://www.fi.muni.cz/studies/fe-mgr/vizi2018.html.cs)

<h3>Společný základ programu</h3>
<ol>
	<li><b><a href="vizi_01">Algoritmy a datové struktury.</a></b> Pokročilé techniky návrhu algoritmů: dynamické programování, hladové strategie, backtracking. Amortizovaná analýza. Vyhledávání řetězců: naivní algoritmus pro hledání řetězců, Karp-Rabinův algoritmus, hledání řetězců pomocí konečných automatů. Algoritmus Knuth-Morris-Pratt. (IV003).</li>
	<li><b><a href="vizi_02">Numerické metody.</a></b> Iterativní metody pro řešení nelineárních rovnic (Newtonova metoda a její modifikace). Přímé metody pro řešení systému lineárních rovnic (Gaussova eliminace, Jacobi, Gauss-Seidel, relaxační metody). Numerická diferenciace, diferenciační schémata. (MA018)</li>
	<li><b><a href="vizi_03">Statistika.</a></b> Diskrétní a spojité náhodné veličiny (NV), základní rozložení. Číselné charakteristiky NV. Centrální limitní věta. Bodové odhady, intervaly spolehlivosti, testování statistických hypotéz, hladina významnosti. Základní parametrické a neparametrické testy, ANOVA, testy nezávislosti NV. Lineární regrese, celkový F-test, dílčí t-testy. (MV013)</li>
	<li><b><a href="vizi_04">3D modelování a datové struktury.</a></b> Mnohoúhelníkové a trojúhelníkové sítě: datové struktury, modelování, filtrování, změna struktury sítě. Implicitní reprezentace a modelování. (PA010)</li>
	<li><b><a href="vizi_05">Křivky a povrchy.</a></b> Implicitní a parametrické reprezentace. Interpolace a aproximace. Cn, Gn spojitost, podmínky spojitosti pro po částech definované funkce. Bézierovy křivky, B-spline křivky, NURBS, Coonsovy křivky a pláty. Povrchy tvořené rekurzivním dělením polygonů. (PB009,PA010)</li>
	<li><b><a href="vizi_06">Strojové učení.</a></b> Strojové učení a rozpoznávání vzorů: problém klasifikace a regrese, shluková analýza, učení s&nbsp;učitelem a bez učitele. Vícevrstvé neuronové sítě, vícevrstvé perceptrony, ztrátové funkce, zpětná propagace. Hopfieldova síť, konvoluční sítě, rekurentní sítě, samo-organizující mapy. (PV021)</li>
	<li><b><a href="vizi_07">Grafy a grafové algoritmy.</a></b> Reprezentace grafů. Souvislost grafu, rovinné grafy. Prohledávání grafu do šířky a do hloubky, nejkratší vzdálenosti, kostry, toky v&nbsp;sítích. Algoritmy: Bellman-Ford, Dijkstra, Ford-Fulkerson, Push-Relabel, maximální párování v&nbsp;bipartitních grafech. (IB000, IB002, IV003)</li>
	<li><b><a href="vizi_08">Modelování a projekce.</a></b> Homogenní souřadnice, modelovací, pohledová a projekční matice, perspektivní a ortografická projekce. Základní afinní transformace. (PV189, PV112)</li>
	<li><b><a href="vizi_09">Zpracování rastrového obrazu.</a></b> Bodové transformace. Histogram, vyrovnání histogramu, analýza histogramu. Lineární a nelineární filtry. Detekce hran. Fourierova transformace. Vzorkovací teorém, převzorkování, geometrické transformace. Vlnková transformace. Houghova/Radonova transformace. (PB130/PV131)</li>
	<li><b><a href="vizi_10">Analýza rastrového obrazu.</a></b> Segmentace obrazu, algoritmy značení komponent, popis objektů, klasifikace objektů. Výpočet mapy vzdáleností. Základy matematické morfologie (dilatace a eroze, otevření a uzavření, hit-or-miss, top-hat, watershed). (PB130/PV131)</li>
</ol>

### Specializace
<details>
	<summary><h3>Analýza a zpracování obrazu</h3></summary>
	<ol>
		<li><b><a href="azo_01">Pořizování obrazových dat.</a></b> Zdroje a detektory záření, kamery a jejich vlastnosti, druhy šumu. Kódování, přenos a ukládání obrazu. Formování obrazu v&nbsp;optických soustavách, optické rozlišení, PSF, optické vady, mikroskopy a teleskopy. Detekce vícerozměrných obrazových dat (3D, spektrálních, časových sérií). Automatizace pořizování obrazové informace. (PA172)</li>
		<li><b><a href="azo_02">Digitální filtry.</a></b> Diskrétní transformace a jejich optimalizační strategie; Rekurzivní filtrace; Dekonvoluce; Obrazové deskriptory; Ztrátová/neztrátová komprese obrazu; Video komprese; Řiditelné filtry. (PA171)</li>
		<li><b><a href="azo_03">Digitální geometrie.</a></b> Digitalizační modely (Gauss, Jordan, průsečíky s&nbsp;mřížkou). Odhad geometrických a topologických vlastností digitálních množin (délkové a plošné míry, Eulerova charakteristika), výpočet digitálních metrik (Euklidovské a geodetické) a jejich aproximace. (PA170)</li>
		<li><b><a href="azo_04">Matematická morfologie.</a></b> Vlastnosti morfologických operátorů (uspořádání, idempotence, apod.). Morfologická a algebraická otevření a uzavření. Granulometrie. Hit-or-miss transformace. Geodetické transformace a morfologická rekonstrukce. Morfologické filtry. Segmentace pomocí matematické morfologie. (PA173)</li>
		<li><b><a href="azo_05">Zpracování obrazu pomocí minimalizace energie.</a></b> Variační filtrování. Aktivní křivky a plochy (geodetický model, Chan-Vese model). Minimalizace pomocí grafových řezů. Variační optický tok. (PA166)</li>
		<li><b><a href="azo_06">Zpracování obrazu pomocí PDE.</a></b> Difúzní filtrování (lineární difuze, nelineární izotropní a nelineární anizotropní difuze). Level set metody (pohyb ve směru normály, pohyb řízený křivostí a pohyb ve vnějším vektorovém poli). Fast marching algoritmus. (PA166)</li>
		<li><b><a href="azo_07">Geometrické algoritmy.</a></b> Konvexní obaly, konstrukce ve 2D a 3D. Voroného diagramy, Delaunayovy triangulace, dualita, prostorové vyhledávání (datové struktury, algoritmy). (MA017, PA010, PA093)</li>
		<li><b><a href="azo_08">GPU programování.</a></b> Architektura, programovací model a optimalizace pro GPU. Paměťové hierarchie v&nbsp;GPU. Model paralelismu na GPU. Příklad jednoduché implementace. Příklady vhodných a nevhodných problémů pro akceleraci pomocí GPU. (PV197,PV227)</li>
	</ol>
</details>
<details>
	<summary><h3>Vývoj počítačových her</h3></summary>
	<ol>
		<li><b><a href="vph_01">Pokročilá počítačová grafika.</a></b> Techniky aproximace objektů. Renderování objemových dat (bodový mrak, techniky rekonstrukce povrchů, přímé renderování objemu). Lokální a globální modely nasvícení. Renderování založené na fyzikálních modelech (PBR). Techniky renderování stínů. (PA010, PA213)</li>
		<li><b><a href="vph_02">Grafické a fyzikální principy.</a></b> Příprava a vývoj scény, grayboxing, zástupné modely (placeholders). Optimalizace výkonu vykreslování (úrovně detailů, odstřelování objektů, MIP mapy). Využití shaderů pro efekty ve hrách. Sledování paprsků, objekty pro detekci kolizí, fyzika hadrové panenky. (PA010, PA199, PA213, PV255).</li>
		<li><b><a href="vph_03">Herní design I.</a></b> Hlavní činnosti herního designera (kreativní, abstraktní, analytická, systematická atd.). Hra, videohra, digitální hra, počítačová hra. Typy hráčů, typy herních zážitků. Herní smyčka, herní dynamika, herní mechanika. (PA215, PA216)</li>
		<li><b><a href="vph_04">Herní design II.</a></b> Symetrická a asymetrická kompetitivní hra. Koncept magického kruhu Johana Huizingy. Emergentní vyprávění. Tutoriál a onboarding. Testování hratelnosti (focus test, play test). (PA215, PA216)</li>
		<li><b><a href="vph_05">Vývoj her.</a></b> Produkční fáze, principy monetizace. Herní rozhraní (fyzická, virtuální), vizuální versus funkční aspekty rozhraní (UI vs. UX). Procedurální generování assetů (terén, textury, rostliny). Seriózní hry (serious games), využití herních principů v&nbsp;neherních oblastech (gamifikace). (PA199, PV255)</li>
		<li><b><a href="vph_06">Umělá inteligence v&nbsp;počítačových hrách.</a></b> Pohyb, kinematika, řízení chování. Prohledávání a hledání cest: A* nad datovými strukturami a heuristiky, reprezentace herního světa, Monte Carlo prohledávání, hierarchické hledání cest. Rozhodování, rozhodovací stromy, stavové automaty, stromy chování. Strategie a taktika, navigační body, taktická analýza. (PA217)</li>
		<li><b><a href="vph_07">Renderování s&nbsp;využitím GPU.</a></b> Principy OpenGL, souřadnicové systémy (prostor světa, prostor kamery, prostor objektů), typy shaderů a jejich použití (vertex, fragment, compute, teselační). Technika stínových map. Principy odloženého stínování a jejich použití. Efekty prostoru obrazu (anti-alias, ambientní okluze). (PV227)</li>
		<li><b><a href="vph_08">Modelování 3D postav.</a></b> Avatar, postava, model. Modelování mnohoúhelníkových sítí (high-poly, low-poly), topologie a modifikace těchto sítí, tvorba textur (maps baking). Kostra modelu a potažení kostry (rigging, skinning). (VV035, VV036)</li>
	</ol>
</details>
<details>
	<summary><h3>Počítačová grafika a vizualizace</h3></summary>
	<ol>
		<li><b><a href="pgv_01">Základy vizualizace.</a></b> Základní metriky pro hodnocení kvality vizualizace, vizuální proměnné. Základní vizualizační techniky pro 1D, 2D, 3D a 4D data. Objemová data – vizualizace explicitních a implicitních povrchů. Geovizualizace – choropletové mapy, kartogramy.(PV251,PA214)</li>
		<li><b><a href="pgv_02">Metody vizualizace.</a></b> Vizualizace multidimenzionálních dat – scatterplot matrix, paralelní souřadnice, skládání dimenzí. Vizualizace hierarchických struktur – treemaps, radiální techniky. Základní třídy interakčních technik, techniky používané v&nbsp;prostoru obrazovky, objektu, dat, datových struktur. (PV251,PA214)</li>
		<li><b><a href="pgv_03">Základy počítačové grafiky.</a></b> OpenGL blokový diagram, GLSL – vertex a fragment shader. Vytvoření GLSL programu. Základní typy vstupních a výstupních proměnných. Druhy grafických primitiv. Vertex Buffer Objects a Vertex Array Objects. Princip rasterizace, framebuffer. (PV112)</li>
		<li><b><a href="pgv_04">Geometrické algoritmy.</a></b> Konvexní obaly, konstrukce ve 2D a 3D. Voroného diagramy, Delaunayova triangulace, dualita, triangulace, triangulace s&nbsp;omezením. Prostorové vyhledávání (datové struktury, algoritmy). (MA017, PA010, PA093)</li>
		<li><b><a href="pgv_05">Techniky dělení prostoru a scény.</a></b> Datové struktury (oct-, quad-, BSP-, k-d stromy), jejich konstrukce a údržba, používané heuristiky. Objemem ohraničující tělesa a jejich hierarchie, cenové funkce, používané heuristiky, způsob konstrukce a použití. Detekce kolizí, vykreslování. (MA017, PA010, PA213)</li>
		<li><b><a href="pgv_06">Vykreslování objemových dat.</a></b> Rekonstrukce povrchu - kontury, objem, bodový mrak. Algoritmus pochodujících kostek. Zjednodušování sítí. Přímé vykreslování objemových dat. (PA010)</li>
		<li><b><a href="pgv_07">Lokální a globální modely osvětlení.</a></b> BRDF, renderovací rovnice OVTIGRE, Monte Carlo and sledování cest, fotonové mapy, participující média, BSSRDF modely. Textury: mapování, filtrování, syntéza. (PA010, PA213)</li>
		<li><b><a href="pgv_08">Renderování v&nbsp;reálném čase.</a></b> Ořezávání, techniky PVS, vykreslování s&nbsp;různou úrovní detailů (LOD rendering), vykreslování terénu. Stíny: tvrdé stíny, měkké stíny, techniky vykreslování stínů v&nbsp;prostoru scény a v&nbsp;obrazovém prostoru. (PA010, PA213)</li>
		<li><b><a href="pgv_09">Zpracování obrazu pomocí minimalizace energie.</a></b> Variační filtrování. Aktivní křivky a plochy (geodetický model, Chan-Vese model). Minimalizace pomocí grafových řezů. Variační optický tok. (PA166)</li>
		<li><b><a href="pgv_10">Zpracování obrazu pomocí PDE.</a></b> Difúzní filtrování (lineární difuze, nelineární izotropní a nelineární anizotropní difuze). Level set metody (pohyb ve směru normály, pohyb řízený křivostí a pohyb ve vnějším vektorovém poli). Fast marching algoritmus. (PA166)</li>
	</ol>
</details>
<details>
	<summary><h3>Grafický design</h3></summary>
	<ol>
		<li><b><a href="gd_01">Historie grafického designu.</a></b> Návaznost historických milníků oboru na tiskové techniky: vynález knihtisku, litografie, serigrafie, ofsetu, digitálního tisku. Významní tvůrci. Historie plakátu, firemního stylu, vizuálně informačních systémů, knihy. Vznik počítačové grafiky a vliv na grafický design. (PV123,PV078)</li>
		<li><b><a href="gd_02">Bauhaus a mezinárodní typografický styl.</a></b> Umělecké směry a hnutí 19. – 20. století ovlivňující vznik a tvorbu umělecko-průmyslové školy Bauhaus. Bauhaus v&nbsp;letech 1919 – 1933. Ředitelé a vyučující působící v&nbsp;Bauhausu. Významní tvůrci a průkopníci grafického designu 1. poloviny 20. století, jejich vliv na současnou podobu grafického designu. (PV123,PV078)</li>
		<li><b><a href="gd_03">Písmo - základní pojmy, tvorba písma.</a></b> Písmo. Základní pojmy: znak, jeho druhy a části, písmová osnova, typy a druhy písem, písmová rodina. Tvorba písma dříve a dnes, počítačový font a jeho editory, současní významní tvůrci písem a písmolijny. (PV123,PV084)</li>
		<li><b><a href="gd_04">Historie a klasifikace písem.</a></b> Písmo. Klíčová období ve vývoji písma, významní tvůrci písem různých historických období. Klasifikace písem, Solperova klasifikace (statický×dynamický princip, serifová×bezserifová písma, písma kaligrafická a volně psaná). (PV123,PV084)</li>
		<li><b><a href="gd_05">Typografie - základní pojmy, druhy sazby.</a></b> Původní a současný pojem typografie. Kuželka, stupeň písma, typografické měrné systémy. Sazba a její druhy, sazební obrazec a jeho konstrukce. Odstavec, jeho oddělování a zarovnání, parchanty. Sazební editory. (PV123,PV066)</li>
		<li><b><a href="gd_06">Historie typografie, pravidla sazby.</a></b> Typografie. Klíčová období ve vývoji typografie od vynálezu knihtisku po současnost. Významní teoretici typografie. Pravidla sazby: dělení slov, jednoznakové předložky, mezery, uvozovky, číslice. Pravidla sazby v&nbsp;angličtině. Typografické korektury dříve a nyní. (PV123,PV066)</li>
		<li><b><a href="gd_07">Vizuální komunikace.</a></b> Definice vizuální komunikace. Neverbální komunikace, fenomén uncanny valley. Reprezentace, eidetická redukce. Znak, triadický model znaku podle Ch. S. Peirce, ikona, index, symbol. Teorie mýtu podle Rolanda Barthese. Principy tvarové psychologie. (PV123)</li>
	</ol>
</details>
