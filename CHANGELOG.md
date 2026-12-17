# LiveBuilds Changelog

Official Website: [https://livebuilds.lol](https://livebuilds.lol) · Web Patch Notes: [https://livebuilds.lol/patch-notes/](https://livebuilds.lol/patch-notes/) · Latest Release: [Download Latest](https://github.com/RudolfBlodstrupmoen/livebuilds-releases/releases/latest)

---

## v1.6.6-beta — 2026-12-16 (LoL Patch 26.23)

**Sharper Tank Build Stability, Faster Augment Detection, and 18-Language Polish**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.6.6-beta/](https://livebuilds.lol/patch-notes/v1.6.6-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/26-23/](https://livebuilds.lol/lol-patch/26-23/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **Fixed:** Prevented false AP build overrides when buying components of planned hybrid or tank items on locked frontline builds.
- **Improved:** Faster augment offer wake-up after deaths and self-healing pre-warm recovery when an augment is picked quickly.
- **Fixed:** Eliminated stale augment rollback checks from earlier rounds and refreshed live enemy armor and magic-resist item counts in match summaries.
- **Improved:** Completed a full 18-language localization polish, separating Norwegian Bokmal and Nynorsk with authentic regional League terminology.

---

## v1.6.4-beta — 2026-12-16 (LoL Patch 26.23)

**Cleaner Per-Match Diagnostics and Reduced Local Disk Footprint**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.6.4-beta/](https://livebuilds.lol/patch-notes/v1.6.4-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/26-23/](https://livebuilds.lol/lol-patch/26-23/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **Improved:** Replaced accumulating startup session folders with a single rolling pre-match folder so idle launches never clutter disk storage.
- **Improved:** Organized live match diagnostics into clean champion-and-date folders as soon as a match starts, keeping recent matches easy to locate.
- **Fixed:** Improved startup log cleanup resilience when restarting the app quickly on Windows.

---

## v1.6.3-beta — 2026-12-16 (LoL Patch 26.23)

**Sharper Augment and Item Coverage, Cleaner Diagnostics, and Reliability Fixes**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.6.3-beta/](https://livebuilds.lol/patch-notes/v1.6.3-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/26-23/](https://livebuilds.lol/lol-patch/26-23/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **Improved:** Expanded playmaker, dive, defensive, utility, and early-economy augment evaluations across all 173 ARAM Mayhem champions while preserving strict anti-synergy trap vetoes.
- **Improved:** Refined item recommendations for shield-breaking, ally-comp support items, magic-resist shred, anti-kite slows, and damage-over-time matchups.
- **Fixed:** Resolved an item catalog leak and improved match diagnostics upload reliability with automatic startup retry and accurate version reporting.
- **New:** Added lightweight augment offer coverage tracking to help spot under-recommended cards across patches.

---

## v1.6.2-beta — 2026-12-16 (LoL Patch 26.23)

**3-Pillar Adaptive Learning, Cleaner Augment Locking, and Live Data Sync**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.6.2-beta/](https://livebuilds.lol/patch-notes/v1.6.2-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/26-23/](https://livebuilds.lol/lol-patch/26-23/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added a compact live patch-data status indicator with one-click refresh so item and augment facts stay current automatically.
- **Improved:** Upgraded post-match learning across Champion Select, Augment Cards, and Item Recommendations with automatic remake and grief-build filtering.
- **Improved:** Distinguished team-wide Armor and Magic Resist shred from personal percentage penetration, prevented duplicate Grievous Wounds picks, and blocked marksman Crit items on full Tank builds.
- **Fixed:** Strengthened item-shop occlusion and level slot-cap checks so shop text never triggers false augment cards or rolls back locked augments.
- **Fixed:** Improved 1440p overlay sizing, tightened stale directive auto-clearing, reduced redundant pre-warm updates, and added automatic 10-match log rotation with permanent match history.

---

## v1.6.1-beta — 2026-12-14 (LoL Patch 26.23)

**Faster Failover, Smarter Core-Synergy Guards, and Cleaner Augment Locking**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.6.1-beta/](https://livebuilds.lol/patch-notes/v1.6.1-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/26-23/](https://livebuilds.lol/lol-patch/26-23/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added automatic clearing and a one-click reset button whenever an active Full AP or Full AD build override conflicts with your completed items.
- **Improved:** Added fast automatic failover and brief retry cooldowns during temporary cloud advisor outages so recommendations stay responsive across entire matches.
- **Improved:** Upgraded Tooth Fairy and Armor Penetration scaling against armored tank lobbies so multi-target carries and physical burst items rank accurately.
- **Improved:** Tightened core-synergy scoring for Tank engines and zero-Crit On-Hit marksmen, plus improved Card Overlay verdict accuracy and chip clarity.
- **Fixed:** Paused augment detection and lock rollbacks while the item shop is open or closing so shop prices can no longer overwrite a locked augment.
- **Fixed:** Filtered non-selectable tokens from post-match augment summaries, preserved player details in diagnostic reports, and clamped the Shop HUD cleanly inside the bottom screen edge.

---

## v1.6.0-beta — 2026-12-14 (LoL Patch 26.23)

**Multiplicative Core-Engine Synergy, 43 High-Roll Blueprints, and Full 18-Language Support**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.6.0-beta/](https://livebuilds.lol/patch-notes/v1.6.0-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/26-23/](https://livebuilds.lol/lol-patch/26-23/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added 43 verified ARAM Mayhem High-Roll Blueprints with strict round and lobby entry gates so off-meta pivots only unlock when the right augment and matchup align.
- **New:** Added live mathematical Breakpoint progress pills, concise execution micro-tips, and a 6-item Stat Anvil Forge priority advisor with optional late-game boot-sell guidance.
- **New:** Added full 18-language localization coverage for every new Blueprint micro-tip, trap warning, Breakpoint label, and Forge priority message.
- **Improved:** Upgraded item ranking to a multiplicative Core-Engine Synergy gate so defensive counterplay always feeds your champion's active build instead of leaking pure tank items onto carries, mages, or assassins.
- **Improved:** Added Hubris, Rite Of Ruin, and Sword of Blossoming Dawn to the Patch 16.24 ARAM Mayhem catalog and upgraded Weapon of Destiny first-item prioritization.
- **Fixed:** Added hard trap vetoes for Protein Shake on Dr. Mundo, Marksmage on Katarina, Jeweled Gauntlet on Garen, Infernal Conduit on Twitch, It's Killing Time on Heimerdinger, and Cruelty on Thresh.

---

## v1.5.1-beta — 2026-12-14 (LoL Patch 26.23)

**Ethereal Weapon & Heartsteel Synergy Overhaul, Cleaner Shop Adaptation, and HUD Polish**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.5.1-beta/](https://livebuilds.lol/patch-notes/v1.5.1-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/26-23/](https://livebuilds.lol/lol-patch/26-23/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **Improved:** Ethereal Weapon now recognizes ability-triggered Heartsteel, Titanic Hydra, Rylai's, and Riftmaker synergies while avoiding low-uptime Spellblade traps on toggle-ability champions.
- **Improved:** Augment card ratings now surface Ethereal Weapon as a top pick for continuous damage-over-time and aura kits.
- **Fixed:** Stopped non-healing tanks with Riftmaker from falsely forcing late-game anti-heal detours, and prevented Tear upgrades like Muramana from triggering false Lethality pivots.
- **Fixed:** Reduced redundant late-game shop refreshes on final-slot builds and smoothed locked HUD resizing.

---

## v1.5.0-beta — 2026-12-13 (LoL Patch 16.24)

**Patch 26.24 Augment Intelligence, Hard Trap Vetoes, Exodia Bridges, and 5.00 AS Cap Fix**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.5.0-beta/](https://livebuilds.lol/patch-notes/v1.5.0-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added mode-aware Attack Speed cap math (5.00 in ARAM Mayhem, 3.003 standard, 1.50 on Zeri), scaling melee aura estimates (15 at Lvl 1 up to 25 at Lvl 18), Semi-Unique Tear stacking rules after transformation, and Icathia's Fall double Immolate support.
- **New:** Added deterministic trap vetoes with Stealth Carbon Coral warnings for Draw Your Sword (Miss Fortune, Smolder, late Kayle, Runaan's owners), Back To Basics (shapeshifters and ult-core kits), Glass Cannon (ranged and Warmog's or Moonstone users), Can't Touch This (channeled ults), Big Shot (on-hit carries), Purist - Caster (auto-attackers outside the whitelist), Tickle Monster, and Arcane Axiom (Shyvana).
- **Improved:** Added live state mutations when rule-bending augments lock: Draw Your Sword unlocks melee bruiser items and boosts Scopiest/Scopier/Scoped Weapons while blocking Runaan's Hurricane; ADAPt and escAPADe refine cross-stat bridges and block Seraph's Embrace under escAPADe; One Hit Wonder disables Attack Speed and Ability Haste saturation penalties.
- **Improved:** Added seven verified Exodia chains and item bridge guards, including Apex Inventor 50 percent item cooldown reduction, Ethereal Weapon with Dusk and Dawn, Weapon of Destiny Slot-1 raw-stat protection, naked Slot-1 Runaan's guard, and Circle of Death item bug blocks (Riftmaker on Vladimir and Rylai's on Nunu).
- **Fixed:** Added Round 1-4 scaling curves (decaying slow quests in Round 3-4 while boosting instant completions like Wooglet's Witchcap and Icathia's Fall), Command Line weakest-slot hints, and concise tactical micro-tips.

---

## v1.4.0-beta — 2026-12-13 (LoL Patch 16.24)

**Smarter Enemy Resistance Math, Crit Build-Identity Protection, and Live Spell-Augment Detection**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.4.0-beta/](https://livebuilds.lol/patch-notes/v1.4.0-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added live enemy bonus resistance tracking, verified healing-source detection, true item-adjusted damage splits, build-identity locking, and Port 2999 spell-augment detection (such as Clown College Deceive).
- **Improved:** Calibrated armor and magic penetration recommendations against zero-resist lobbies so early Lord Dominik's Regards and Void Staff no longer outrank flat damage or Mortal Reminder when enemies build no resistances.
- **Improved:** Added committed AD crit build-identity protection and Attack Speed cap awareness (above 2.50 AS), preventing on-hit augments like Mystic Punch from pulling crit builds into Nashor's Tooth, Morellonomicon, or Guinsoo's Rageblade while strengthening Runaan's Hurricane synergy.
- **Fixed:** Enforced full Lifeline item exclusivity (blocking Maw of Malmortius when Immortal Shieldbow is owned), added Kaenic Rookern coverage against heavy AP burst, and added a survival gate that blocks risky offensive pivots when dying heavily or holding defensive components.
- **Fixed:** Refined augment card tie-breaking (prioritizing permanent range like Scopier Weapons and flagging Still Here against heavy burst), fixed Solo-Melee ally counting, prevented stale patch balance modifiers, tightened OCR fallback matching, and added completed enemy items to match diagnostic logs.

---

## v1.3.0-beta — 2026-12-13 (LoL Patch 16.24)

**Redesigned Stealth Carbon Desktop Home, Live & Overlay Hub, and Full 18-Locale Audits**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.3.0-beta/](https://livebuilds.lol/patch-notes/v1.3.0-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Rebuilt the desktop home window in Stealth Carbon and Prismatic Pulse with a 56px top command bar (Match History, Live & Overlay, Settings), live Port 2999 readiness indicator, and a clean bottom telemetry footer.
- **New:** Added instant match history search, Season Pulse W-L ring, masked champion hero headers, framed 3x2 Final Build item tiles, 2x2 Augment cards, unified tabular-nums KPI strip, and a Prismatic post-game AI Strategist audit card.
- **New:** Added the dedicated Live & Overlay tab featuring live Riot Client and Port 2999 readiness, hotkey reference, 1-click overlay testing, position and scale reset, and an interactive overlay preview.
- **Improved:** Left-aligned the AI STRATEGIST callout across both the in-game overlay and post-game view, added double-punctuation cleanup (such as BONK!. to BONK!), and localized post-game audit breakdowns across all 18 languages.
- **Fixed:** Eliminated Qt stylesheet parse warnings, fixed ampersand button labels, and positioned the status popover cleanly below the top command bar.

---

## v1.2.0-beta — 2026-12-13 (LoL Patch 16.24)

**Stealth Carbon & Prismatic Pulse redesign with custom overlay frame, Satin Pearl logo, and unified typography**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.2.0-beta/](https://livebuilds.lol/patch-notes/v1.2.0-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Full Stealth Carbon & Prismatic Pulse redesign: Every desktop window, dialog, overlay, and settings view now shares the calm carbon palette (#0B0C10 / #13151A / #1B1D23) with crisp cyan primary actions and calibrated semantic pills matching livebuilds.lol.
- **New:** Signature Prismatic overlay frame & AI Strategist callout: The in-game overlay now renders a razor-sharp anti-aliased 1.5px iridescent Prismatic border and a recessed AI Strategist panel with a curved Prismatic Violet accent.
- **Improved:** New Satin Pearl Dual-Facet LB logo & unified typography: Rolled out the redesigned octagon monogram across the window icon, system tray, and installer alongside Plus Jakarta Sans headings, Inter UI text, and tabular JetBrains Mono readouts.
- **Improved:** Refined readability & contrast: Replaced legacy dark-blue surfaces and gold-first chrome with anti-halation off-white text, recessed segmented controls, and high-contrast augment rarity pills.

---

## v1.1.0-beta — 2026-12-13 (LoL Patch 16.24)

**Streamlined Settings, zero-config Riot Client detection, and sharper ARAM Mayhem build and augment accuracy**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.1.0-beta/](https://livebuilds.lol/patch-notes/v1.1.0-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Streamlined Settings window: Removed audio cues and diagnostic clutter, merged privacy toggles into one control, and added automatic League folder and language detection through the Riot Client.
- **Improved:** Sharper bruiser, tank, and on-hit recommendations: Better handles single-hit empowered builds versus multi-hit armor shred, Urgot Purge synergy, Atma's Reckoning HP-bruiser capstones, and true enemy item-gold threat tracking.
- **Fixed:** More accurate Augment Cards: Fixed AD-to-Attack Speed conversion evaluations, prioritized your active build plan for shared components, localized mid-match slot updates, and preserved Q/W/E/R ability labels in augment tooltips.
- **Fixed:** Smoother in-game detection: Opening the Item Shop no longer interrupts active Augment Cards, Summoner's Rift role-quest boots are preserved properly, unsupported modes like TFT and Spectator are safely ignored, and end-of-game detection is instant with cleaner match stats.

---

## v1.0.9-beta — 2026-12-12 (LoL Patch 16.24)

**Multilingual tank accuracy, reliable slow-close Augment locking, and cleaner reroll reads**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.0.9-beta/](https://livebuilds.lol/patch-notes/v1.0.9-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **Fixed:** Multilingual tank archetype accuracy: Fixed compound labels like AP-tank and non-English enemy phrases (e.g. mot AP-poke) so pure tank builds with 0 AP always keep frontline items ahead of offensive AP items.
- **Fixed:** Reliable slow-close Augment locking: Extended the armed card-selection commit window from 4s to 7s when no conflicting click occurs, so slow modal closes lock cleanly without stalling pre-warming.
- **Improved:** Cleaner post-reroll card recognition: Added a short 400ms settle debounce on rerolled slots and required stronger confirmation for fallback matches to prevent mid-flip ghost reads.

---

## v1.0.8-beta — 2026-12-12 (LoL Patch 16.24)

**Instant ARAM shop feel, unified off-meta intelligence, and full mode awareness**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.0.8-beta/](https://livebuilds.lol/patch-notes/v1.0.8-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **Improved:** Faster ARAM shop flow: Added smart alive and death pre-warming so build updates often sit ready the second you press P, plus mid-flight protection that strips items and boots you already purchased.
- **New:** Unified custom builds & converters: Locked build directives now guide both items and Augment cards together, with much stronger support for converter augments like ADAPt and escAPADe (Manamune, Spear of Shojin, Hubris, Eclipse).
- **New:** True game mode separation: Summoner's Rift, Classic ARAM, and ARAM Mayhem now run dedicated map legality and coaching rules, powered by an automated patch 16.24.1 truth table.
- **Fixed:** Sharper build accuracy: Fixed false enchanter tags on self-shield champions, false crit threats from single-Collector lethality builds, double-mana crowding on mages, passive AP/Armor stat distortion, and Infinity Edge crit follow-ups.
- **Improved:** Cleaner HUD & overlay: Added a one-line reasoning bar and directive badge to the Monitor 1 shop strip, fixed refresh flashing, restored the 3rd queued item on Monitor 2, fixed Augment card chip clipping, and upgraded Augment math to curved Riot stat scaling.

---

## v1.0.7-beta — 2026-12-12 (LoL Patch 16.24)

**18-language support, searchable language switcher, and localization polish**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.0.7-beta/](https://livebuilds.lol/patch-notes/v1.0.7-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added 18-language support with a searchable language switcher in the desktop app title bar.
- **New:** Added crisp flag icons and instant live switching across the dashboard, overlays, dialogs, and tray menu.
- **Improved:** Added direct access to the LiveBuilds Privacy Policy from Settings.
- **Fixed:** General stability, readability, and localization polish across match summaries and dialogs.

---

## v1.0.6-beta — 2026-12-11 (LoL Patch 16.24)

**Refreshed visual identity and sharper in-game legibility**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.0.6-beta/](https://livebuilds.lol/patch-notes/v1.0.6-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Introduced the refreshed LiveBuilds visual identity across the desktop app and in-game overlays.
- **Improved:** Updated app, taskbar, tray, and installer icons to match the new LiveBuilds emblem.
- **Improved:** Improved in-game Shop HUD and live adaptation badge legibility during busy matches.

---

## v1.0.5-beta — 2026-12-11 (LoL Patch 16.24)

**Smoother onboarding and background stability**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.0.5-beta/](https://livebuilds.lol/patch-notes/v1.0.5-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added streamlined closed-beta activation on startup.
- **Improved:** Improved background diagnostics and log cleanup to keep the app lightweight.
- **Fixed:** General stability improvements across long sessions.

---

## v1.0.4-beta — 2026-12-09 (LoL Patch 16.24)

**Sharper mid-game adaptation and ARAM Mayhem polish**

Full Illustrated Patch Notes: [livebuilds.lol/patch-notes/v1.0.4-beta/](https://livebuilds.lol/patch-notes/v1.0.4-beta/) · LoL Patch Sync: [livebuilds.lol/lol-patch/16-24/](https://livebuilds.lol/lol-patch/16-24/) · Augments: [livebuilds.lol/augments/](https://livebuilds.lol/augments/)

- **New:** Added clearer visual context for augment and item synergy choices in fountain.
- **Improved:** Sharper mid-game adaptation to enemy threats and improved team awareness.
- **Improved:** Cleaner live overlay feedback and ARAM Mayhem polish.
- **Fixed:** Resolved rare overlay positioning quirks across display scaling setups.
