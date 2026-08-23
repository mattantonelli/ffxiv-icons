# FFXIV Icons

## Introduction

A brief and incomplete guide to the UI icons that can be extracted from the FFXIV game data.

If you are looking for user interface elements (e.g. anything that pops up in a rectangular interface), there is a good chance they come from ULD spritesheets, not UI icons. ULD files are generally well named, so they are not included in this reference.

[Learn how you can contribute!](CONTRIBUTING.md)

## Resources

- [Alpha](https://github.com/NotNite/Alpha) – Browse icons, ULDs, maps, and more
- [Saint Coinach](https://github.com/xivapi/SaintCoinach) – Dump all icons as PNGs
  - Download `SaintCoinach.Cmd.zip` from the latest release and run the `ui` command
- [XIV ID](https://arcanedisgea.github.io/xiv-id) – Search icons by name
- [XIVAPI](https://v2.xivapi.com/docs/guides/assets) – Retrieve icons by ID

## Reference

```rb
000000 - 000099: main commands/menu icons
000100 - 000149: general actions, traits, and duty actions
Class Actions
000150 - 000199: gladiator actions
000200 - 000249: pugilist actions
000300 - 000349: lancer actions
000350 - 000399: archer actions
000400 - 000449: conjurer actions
000450 - 000499: thaumaturge actions
000500 - 000549: arcanist actions
000550 - 000599: arcanist pet actions
000600 - 000649: rogue actions
Other Actions
000650 - 000699: extras section of actions & traits
000700 - 000749: performance notes
000750 - 000779: performance instruments
000780 - 000789: unused
000790 - 000799: squadron orders
Role Abilities
000800 - 000819: tank role abilities
000820 - 000839: melee dps role abilities
000840 - 000859: ranged dps role abilities
000860 - 000879: caster dps role abilities
000880 - 000899: healer role abilities
Chocobo
000900 - 000924: companion (chocobo) orders
000925 - 000999: companion (chocobo) traits
Gatherer Abilities
001000 - 001049: miner abilities
001050 - 001099: botanist abilities
001050 - 001499: fisher abilities
Crafter Abilities
001500 - 001549: carpenter abilities
001550 - 001599: blacksmith abilities
001600 - 001649: armorer abilities
001650 - 001699: goldsmith abilties
001700 - 001749: leatherworker abilities
001750 - 001799: weaver abilities
001800 - 001849: alchemist abilities
001850 - 001899: culinarian abilities
001900 - 001924: shared gatherer abilities
001925 - 001999: shared crafter abilities
Job & Pet Actions
002050 - 002074: warrior actions
002075 - 002099: dragoon actions
002100 - 002124: bard actions
002125 - 002149: white mage actions
002150 - 002174: black mage actions
002500 - 002524: paladin actions
002525 - 002549: monk actions
002550 - 002574: warrior actions
002575 - 002599: dragoon actions
002600 - 002624: bard actions
002625 - 002649: white mage actions
002650 - 002674: black mage actions
002675 - 002699: summoner actions
002700 - 002709: titan-egi actions
002710 - 002719: garuda-egi actions
002720 - 002729: ifrit-egi actions
002730 - 002799: summoner pet actions
002800 - 002824: scholar actions
002825 - 002899: scholar pet actions
002900 - 002949: ninja actions
002950 - 002974: paladin actions
002975 - 002999: monk actions
003000 - 003049: machinist actions
003050 - 003099: dark knight actions
003100 - 003149: astrologian actions
003150 - 003199: samurai actions
003200 - 003249: red mage actions
003250 - 003399: blue mage actions
003400 - 003449: gunbreaker actions
003450 - 003499: dancer actions
003500 - 003549: machinist actions
003550 - 003599: astrologian actions
003600 - 003649: reaper actions
003650 - 003699: sage actions
003700 - 003799: viper actions
003800 - 003899: pictomancer actions
Mount & Minion Actions
004000 - 004399: mount action icons (green)
004400 - 004999: minion action icons (blue)
005100 - 005190: "spn"
Traits
005200 - 005224: gladiator/paladin traits
005225 - 005249: pugilist/monk traits
005250 - 005274: marauder/warrior traits
005275 - 005299: lancer/dragoon traits
005300 - 005324: archer/bard traits
005325 - 005349: conjurer/white mage traits
005350 - 005374: thaumaturge/black mage traits
005375 - 005399: arcanist/summoner traits
005400 - 005424: rogue/ninja traits
005425 - 005449: miner traits
005450 - 005474: botanist traits
005475 - 005524: fisher traits
005525 - 005599: monk traits
005600 - 005649: bard traits
005650 - 005674: black mage traits
005675 - 005699: summoner traits
005700 - 005724: scholar traits
005725 - 005999: ninja traits
006000 - 006049: machinist traits
006050 - 006099: dark knight traits
006100 - 006149: astrologian traits
006150 - 006199: samurai traits
006200 - 006249: red mage traits
006250 - 006299: blue mage traits
006300 - 006349: gunbreaker traits
006350 - 006399: dancer traits
006400 - 006449: reaper traits
006450 - 006499: sage traits
006500 - 006549: viper traits
006550 - 006799: pictomancer traits
006800 - 006824: tank traits
006825 - 006849: healer traits
006850 - 006949: dps traits
006950 - 006999: crafter shared traits
Other Actions
008000 - 008999: fashion accessory actions (purple)
009000 - 009099: companion traits & pvp actions (overflow from following category)
009100 - 009799: pvp actions
009800 - 009899: pvp traits (defunct)
009900 - 009999: pvp quick chat
Status Effects
010000 - 019599: status effects
Other Actions (contined)
019600 - 019799: event actions
019800 - 019949: mount actions
019950 - 019999: fashion accessory actions

Items
020000 - 020199: crystals
020200 - 020399: materia
020400 - 020599: dark matter
020600 - 050499: {{more items}}
050500 - 050599: housing exterior, roof fixtures
050600 - 050699: housing exterior, walls
050700 - 050799: housing exterior, windows
050800 - 050999: housing exteriors
051000 - 051099: housing interior, floorings
051100 - 051199: housing interior, ceiling lights
051200 - 051299: housing interior, walls
051300 - 051599: housing furniture, wall-mounted
051600 - 051899: housing furniture, tables
051900 - 051924: housing furniture, aquarium trimmings
051925 - 051999: housing furniture, wall-mounted (continued)
052000 - 052099: housing furniture, rugs
052100 - 052399: housing furniture, garden
052400 - 052999: housing furniture, furnishing
053000 - 053899: housing furniture, tabletop
053900 - 053999: island sanctuary, fixtures
054000 - 054049: gear, sashes (defunct)
054050 - 054224: gear, belt (defunct)
054225 - 054399: gear crafted from flowers
054400 - 054799: gear, rings
054800 - 055199: gear, necklaces
055200 - 055599: gear, earrings
055600 - 055999: gear, bracelets
056000 - 056499: gear, hands (continuted)
056500 - 056974: gear, head (continued)
056975 - 057399: gear, chest (continued)
057400 - 057799: gear, legs (continued)
057800 - 057999: gear, feet (continued)
058000 - 058299: fashion accessories (grey)
058300 - 058499: gear crafted from flowers (continued)
058500 - 058999: chocobo bardings

059000 - 059399: mount actions
059400 - 060000: minion (item icon)
060001 - 060024: misc markers (includes physical damage, magical damage, special damage)
060025 - 060049: misc system icons
060050 - 060059: gathering item
060060 - 060069: system mail icons
060070 - 060079: active info icons
060080 - 060089: quest progress
060090 - 060099: npc indicators (hunt mark, chain mark, fate starters, etc)
060100 - 060199: item categories (marketboard)
060200 - 060249: weather
060250 - 060299: special weather
060300 - 060499: map symbols
060500 - 060509: map fate markers
060510 - 060540: map fate objects
060541 - 060639: map markers (continued)
060640 - 060649: status icons
060650 - 060664: elemental icons
060665 - 060669: pvp (says party list but has nothing to do with party list)
060670 - 060679: spear fishing harpoons
060680 - 060719: npc indicators (continued)
060720 - 060729: fate markers
060730 - 060749: fate objective
060750 - 060799: map marker, housing
060800 - 060859: duty list icons
060860 - 060869: leve kind
060870 - 060879: grand company
060880 - 060889: starting city (used in teleport menu)
060890 - 060899: country image (used when choosing a starting class)
060900 - 060999: map markers, continued
061000 - 061199: company logos (credits)
061200 - 061209: signs, target to attack
061210 - 061219: signs, target to bind
061220 - 061229: signs, target to ignore
061230 - 061239: signs, shapes (square, circle, plus, triangle)
061240 - 061249: waymarks
061250 - 061289: duty actions
061290 - 061299: pvp countdown
061300 - 061309: signs, target to attack (large)
061310 - 061319: signs, target to bind (large)
061320 - 061329: signs, target to ignore (large)
061330 - 061339: signs, shapes (square, circle, plus, triangle) (large)
061340 - 061349: waymarks (large)
061350 - 061369: name plate icon (???)
061370 - 061376: pvp countdown (large)
061377 - 061389: pvp team icon (large)
061390 - 061399: npc markers
061400 - 061409: quest category, grand company
061410 - 061419: quest types
061420 - 061429: journal base icons
061430 - 061449: quest types (large)
061450 - 061459: "leve fact" (defunct icons from 1.0)
061460 - 061469: levequest grand company
061470 - 061499: name plate icons
061500 - 061549: online status
061550 - 061599: online status (small)
061600 - 061619: diety symbols
061620 - 061634: diety symbols (large)
061635 - 061649: "battle contents icon" (possibly old pvp icons)
061650 - 061659: rival wings machines
061660 - 061679: custom deliveries portraits
061680 - 061689: hall of the novice cutouts
061690 - 061699: grand company flags (pvp)
061700 - 061719: enemy aggression level indicators
061720 - 061729: npc markers (other)
061730 - 061749: map markers (other)
061750 - 061799: playstyles
061800 - 061854: content finder (duty finder, party finder, world transfer)
061855 - 061899: teleport categories
061900 - 061919: allied society reputation icons
061920 - 061939: "quest kind II" 
061940 - 061959: "quest kind II" (large)
061960 - 061989: online status (continued)
061990 - 061999: allied society reputation icons (continued)
062000 - 062099: class/job icons
062100 - 062199: class/job icons framed
062200 - 062224: gathering types
062225 - 062299: class/job icons (nameplate)
062300 - 062399: class quest type
062400 - 062499: job quest type
062500 - 062519: levemate type
062520 - 062569: crafter role quest journal icons (post stormblood)
062570 - 062579: role base (party finder)
062580 - 062599: role framed
062600 - 062619: map region
062620 - 062639: "map area sea"
062640 - 062659: "map area forest"
062660 - 062679: "map area wild"
062680 - 062699: "map area rock"
062700 - 062719: "map area lake"
062720 - 062739: "map area dravania"
062740 - 062799: "map area avalasia" (air)
062800 - 062899: gear set icons
062900 - 062949: legacy achievement icons
062950 - 062999: achievement icons
063000 - 063150: hunt icons
063151 - 063170: maps (pvp?)
063171 - 063180: ocean fishing route maps
063181: map?
063190 - 063199: submarine maps
063200 - 063874: map overlays
063875 - 064199: map markers (continued)
064200 - 064289: free company actions
064290 - 064299: housing book stamps
064300 - 064499: free company rights
064500 - 064799: field operations actions & items
064800 - 064999: npc actions
065000 - 065899: currencies
065900 - 065999: ocean fishing bonuses
066000 - 066399: macro icons
066400 - 066449: housing appeal categories
066450 - 066499: "circle"?
066500 - 066749: housing crops, vegetable/fruit/other
066750 - 066999: housing crops, flowers
067000 - 067999: fashion accessories, journal entry size
068000 - 068399: mount, journal entry size
068400 - 068999: minion, journal entry size
069000 - 069399: mount footprints
069400 - 069999: minion footprints
070000 - 070099: chocobo racing abilities
070100 - 070119: chocobo racing items
070120 - 070199: island sanctuary animals
070200 - 070219: fishing record locations
070220 - 070299: spearfishing locations
070300 - 070400: ishgard restoration progress
070401 - 070499: variant dungeon record entires
070500 - 070600: variant dungeon record entires (icon)
070601 - 070699: occult crescent record entries
070700 - 070799: cosmic exploration progress
070800 - 070880: cosmic exploration tool levels
070881 - 070959: cosmic exploration planets
070960 - 070979: quest linked marker icons (small)
070980 - 071039: quest linked marker icons (large)
071040 - 071049: map levequest markers
071050 - 071059: map levequest markers (locked)
071060 - 071069: map lore markers
071070 - 071079: map lore markers (locked)
071080 - 071089: guildhest map markers
071090 - 071099: guildhest map markers (locked)
071100 - 071109: triple triad map markers
071110 - 071119: gate map markers
071120 - 071129: novice map markers
071130 - 071139: novice map markers (locked)
071140 - 071149: feature quest map markers
071150 - 071199: feature quest map markers (locked)
071200 - 071209: msq map markers
071210 - 071219: msq map markers (locked)
071220 - 071229: side quest map markers
071230 - 071239: side quest map markers (locked)
071240 - 071249: levequest npc markers
071250 - 071259: levequest npc markers (locked)
071260 - 071269: lore npc markers
071270 - 071279: lore npc markers (locked)
071280 - 071289: guildhest npc markers
071290 - 071299: guildhest npc markers (locked)
071300 - 071309: triple triad npc markers
071310 - 071319: gate npc markers
071320 - 071329: novice npc markers
071330 - 071339: novice npc markers (locked)
071340 - 071349: feature quest npc markers
071350 - 071450: feature quest npc markers (locked)
071451 - 071999: credits
072000 - 072059: blue mage enemies
072060 - 072069: other npc markers
072070 - 072099: other quest map markers
072100 - 072199: blue mage enemies (large)
072200 - 072459: blue mage spells
072460 - 072480: enemy resistances
072481 - 072489: blue mage stage markers
072490 - 072499: elemental weakness markers
072500 - 072554: bozja journal entries
072555 - 072609: bozja journal entries (icons)
072610 - 072619: bozja duel portraits
072620 - 072679: dawntrail trust portraits (vertical)
072680 - 072739: dawntrail trust portraits (horizontal)
072740 - 072999: "SDS party face"
073000 - 073802: npc battle dialogue portraits
073803 - 076000: all saints wake npc silhouettes
076001 - 076039: mahjong tiles (standard)
076040 - 076079: mahjong tiles (doman)
076080 - 076119: mahjong tiles (chinese?)
076120 - 077999: mahjong npc opponent portraits
078000 - 079999: fish prints
080000 - 080009: levequest frames
080010 - 080019: levequest locations
080020 - 080099: levequest cards
080100 - 080149: quest special icons
080150 - 080199: relic journal overlays
080200 - 080399: arr relic enemy portraits
080400 - 080399: arr relic dungeon portraits
080400 - 080599: arr relic fates
080600 - 080729: arr relic levequests
080730 - 080809: heavensward relic weapon overlay
080810 - 080849: shadowbringers relic weapon overlay
080850 - 080889: endwalker relic weapon overlay
080890 - 080999: dawntrail relic weapon overlay
081000 - 081999: sightseeing logs
082000 - 082019: minigame assets
082020 - 082039: orchestrion categories
082040 - 082050: island sanctuary icons
082051 - 082069: blunderville
082070 - 082079: dawntrail trading (part of msq)
082080 - 082099: adventurer plate/portrait ui assets
082100 - 082199: housing interior designs
082200 - 082269: phantom job traits
082270 - 082299: phantom jobs
082300 - 082999: pilgrims traverse status effects
083000 - 083049: maelstrom grand company ranks (large)
083050 - 083099: order of the twin adder grand company ranks (large)
083100 - 083299: immortal flames grand company ranks (large)
083300 - 083349: maelstrom grand company ranks (medium)
083350 - 083399: order of the twin adder grand company ranks (medium)
083400 - 083599: immortal flames grand company ranks (medium)
083600 - 083649: maelstrom grand company ranks (small)
083650 - 083699: order of the twin adder grand company ranks (small)
083700 - 083999: immortal flames grand company ranks (small)
084000 - 084999: hunts
085000 - 085999: Picture & ScreenImage (housing paintings, flashbacks, ui explanations)
086000 - 086799: DescriptionPage
086800 - 086899: ContentsTutorialPage
086900 - 086999: EventTutorialPage
087000 - 087999: triple triad cards
088000 - 089999: triple triad card icons
090000 - 099999: free company crest pieces
100000 - 109999: journal quest banners
110000 - 110999: levequest banners
111000 - 111019: guildleve banners
111020 - 111039: event minigame banners
111040 - 111099: mogpendium content banners
111100 - 111999: gathering foray banners
112000 - 112999: instance banners
113000 - 113999: wondrous tales
114000 - 114099: new game+ categories
114100 - 121694: new game+ ui
120000 - 121694: pre-rendered text (i.e. 'quest accepted', 'duty commenced', 'reputation up!' etc.)
121695 - 121729: hall of the novice challenges
121730 - 121879: pre-rendered text (continued)
121880 - 121889: fish sizes
121890 - 129999: pre-rendered text (continued)

Customization
130000: facepaint (CharaMakeCustomize)
131000 - 136000: hairstyles (CharaMakeCustomize)
137000: hrothgar (CharaMakeCustomize)
138000: viera (CharaMakeCustomize)
139000: hrothiera facepaint (CharaMakeCustomize)

142000 - 149999: pre-rendered text (continued)
150000 - 169999: tutorials
170000 - 180000: errors?
180000 - 180039: letter grades (diadem?)
180040 - 180049: chocobo racing hud
180050 - 180059: various event rankings
180060 - 180094: blunderville text
180095 - 180099: pre-rendered text (continued)
180100 - 180179: web links
180180 - 180199: pre-rendered text (continued)
180200 - 180999: tutorials
181000 - 189999: boss titles
190000 - 190999: portrait backgrounds
191000 - 191999: portrait frames
192000 - 192999: portrait decorations
193000 - 193199: plate backgrounds
193200 - 193653: ???
193654 - 193999: plate backgrounds (continued)
194000 - 194299: plate patterns
194300 - 194699: ??? (appears to be placeholder for future jobs)
194700 - 194999: plate patterns (continued)
195000 - 195999: plate backings
196000 - 196249: plate headers
196250 - 196999: plate footers
197000 - 197999: plate portrait frames
198000 - 198999: plate frames
199000 - 199999: plate accents
200000 - 209999: facewear
210000 - 229999: status effects
230000 - 230099: gpose frames
230100 - 230109: gpose stamps (balloon)
230110 - 230129: gpose stamps (triple triad)
230130 - 230199: gpose stamps (birthday)
230200 - 230299: gpose stamps (small deco)
230300 - 230399: gpose stamps (large deco) (one in here is used as a strategy board object)
230400 - 230499: gpose stamps (symbols)
230500 - 230599: gpose stamps (items)
230600 - 230624: gpose stamps (quest markers)
230625 - 230649: gpose stamps (expressions)
230650 - 230699: gpose stamps (title)
230700 - 230749: gpose stamps (nations)
230750 - 230789: gpose stamps (mahjong tiles)
230790 - 230799: gpose stamps (arcadion)
230800 - 230849: gpose stamps (tape)
230850 - 230899: gpose stamps (job stones)
230900 - 230963: class/job gpose stamps and strategy board objects
230964 - 231049: fanfest gpose stamps + frames
231050 - 233999: 10th anniversary gpose stamps + frames (no longer accessible)
234000 - 234399: gpose stamps (minion drawings)
234400 - 239999: gpose minion stamps + plate accents
240000 - 240024: strategy board backgrounds
240025 - 240099: strategy board symbols
240100 - 240299: strategy board icons
240300 - 240999: strategy board thumbnails
241000 - 241999: cosmic exploration progress
242000 - 242499: beast master pet icons
242500 - 242999: beast master monster icons
243000 - 245999: beast master items
246000 - 246099: "emote" (reaction)
246100 - 246199: emote, facial expressions
246200 - 249999: emotes
250000 - 251703: : hairstyles (CharaMakeCustomize)
```

---

FINAL FANTASY is a registered trademark of Square Enix Holdings Co., Ltd.

FINAL FANTASY XIV © SQUARE ENIX CO., LTD.
