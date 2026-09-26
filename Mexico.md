# Mexico (MEX) Ship Namelists

Source file: `common/units/names_ships/MEX_ship_names.txt`

---

## Overview

Historically, the *Armada de la República Mexicana* served as a coastal defense force during the interwar and WWII eras, operating primarily gunboats and patrol vessels (such as the *Guanajuato*, *Durango*, and *Zaragoza*). Post-war, Mexico acquired destroyers and frigates from the US, continuing a long tradition of naming its vessels after pre-Columbian emperors, independence heroes, and prominent naval figures.

In vanilla Hearts of Iron IV, Mexico's ship namelist file (`MEX_ship_names.txt`) suffered from several issues:
- Severe ANSI/UTF-8 encoding corruption that stripped out letters with diacritics (e.g., "Mxico" instead of "México", "Cuauhtmoc" instead of "Cuauhtémoc").
- Literal cloned lists copied wholesale across hull categories (e.g., Heavy Cruisers copying Light Cruisers, and Battlecruisers copying Battleships).
- Sparse thematic coverage and generic rosters that did not scale well for large alternate-history naval expansions.

**ISNE** overhauls Mexico's naval namelists to provide deep, culturally immersive pools across two balanced tiers: dedicated ship-type categories grounded in authentic Mexican traditions (and plausible extensions of them), and expansive universal thematic pools covering Mexican geography, Aztec deities, and national heroes.

---

## Namelist Groups

### Ship-Type Specific Category

Dedicated namelists tied to specific ship hulls and naval classifications:

| Group Tag | Type | Ship Types | Sample Names |
| :--- | :--- | :--- | :--- |
| `MEX_DD_HISTORICAL` | Destroyers & Escorts | `ship_hull_light destroyer` | Cuauhtémoc, Cuitláhuac, Miguel Hidalgo, Benito Juárez, Emiliano Zapata, Pancho Villa, Juan Escutia, Diego Rivera |
| `MEX_SS_HISTORICAL` | Submarines | `ship_hull_submarine submarine` | Pedro Sainz de Baranda, Virgilio Uribe, Tiburón, Manta, Raya, Orca, Barracuda, Tintorera, Cazón, Pez León |
| `MEX_CL_HISTORICAL` | Light Cruisers | `ship_hull_cruiser light_cruiser` | Aguascalientes, Baja California, Campeche, Veracruz, Acapulco, Cancún, Guadalajara, Monterrey, Tijuana |
| `MEX_CA_HISTORICAL` | Heavy Cruisers & Coastal Defense | `ship_hull_cruiser heavy_cruiser` | Puebla, Celaya, Chapultepec, Churubusco, Veracruz, San Juan de Ulúa, Álamo, Zacatecas, Torreón, 5 de Mayo |
| `MEX_BB_HISTORICAL` | Battleships & Battlecruisers | `ship_hull_heavy battleship battle_cruiser` | Independencia, Libertad, República, Anáhuac, Aztlán, Tenochtitlan, Teotihuacán, Chichén Itzá, Hidalgo, Juárez |
| `MEX_CV_HISTORICAL` | Aircraft Carriers | `ship_hull_carrier carrier` | Quetzalcóatl, Huitzilopochtli, Tláloc, Tonatiuh, Golfo de México, Mar de Cortés, Océano Pacífico |

---

### Universal Thematic Topic Category (Ship Designer)

Universal selection pools available for any ship hull or squadron in the Ship Designer:

| Group Tag | Topic Name | Ship Types | Sample Names |
| :--- | :--- | :--- | :--- |
| `MEX_BIRDS` | Aves | Universal | Águila, Halcón, Cóndor, Zopilote, Albatros, Quetzal, Cenzontle, Águila Real, Halcón Peregrino, Caracara |
| `MEX_FISH` | Peces y Marina | Universal | Tiburón, Delfín, Ballena, Atún, Dorado, Pargo, Huachinango, Robalo, Pulpo, Langosta, Tortuga, Caimán |
| `MEX_STATES` | Estados | Universal | Aguascalientes, Chihuahua, Jalisco, México, Michoacán, Nuevo León, Oaxaca, Puebla, Sonora, Veracruz |
| `MEX_CITIES` | Ciudades | Universal | Acapulco, Cancún, Ensenada, Guadalajara, Monterrey, Tijuana, Ciudad Juárez, Progreso, Tampico, Mazatlán |
| `MEX_RIVERS` | Ríos | Universal | Río Bravo, Río Colorado, Río Usumacinta, Río Grijalva, Río Papaloapan, Río Lerma, Río Santiago, Río Balsas |
| `MEX_AZTECS` | Aztecas | Universal | Cuauhtémoc, Cuitláhuac, Moctezuma, Huitzilopochtli, Quetzalcóatl, Tláloc, Coatlicue, Kukulkán, Chaac |
| `MEX_HEROES` | Héroes Nacionales | Universal | Miguel Hidalgo, José María Morelos, Vicente Guerrero, Benito Juárez, Emiliano Zapata, Pancho Villa, Lázaro Cárdenas |