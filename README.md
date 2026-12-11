# TS Online Idle (All-For-One) - Comprehensive Game Design Document (GDD)

Author: ppy (Technical Architecture & Vision), purr (Co-Architect)

## 1. Core Idle Loop & Portrait Mobile UI (9:16)

- Portrait-first mobile layout (9:16 or 3:4).
- Top 50% of screen: 2.5D Isometric viewport (45-degree angle, Ragnarok / Tree of Savior / TS classic pixel style), 16/32-bit crisp retro sprites, Nearest Neighbor scaling, no anti-aliasing.
- Bottom 50% of screen: UI tabs: Đội hình (Party), Ba lô (Inventory), Nhiệm vụ (Quests), Chợ trời (Marketplace), Bang hội (Guild).
- Auto combat loop: offline and online AFK farming in classic maps: Rừng Trạc Lựu, Tuyết Địa, Rừng Hà Bắc, Dã Ngoại Lạc Dương.
- AFK Chest accumulates Gold, Exp, and crafting materials (gỗ, da, khoáng thạch, vải), plus occasional Ba Đậu Yêu encounter tickets.

## 2. Hybrid Progression Model

### 2.1 AFK Floor (Resonance / Level Sync)
- 5 core pillar slots set the base level for all other bench pets and tướng.
- Removes tedious grinding for newly caught pets.

### 2.2 Hardcore Soul Ceiling (Reborn and Growth Rates)
- Chuyển Sinh (RB1): requires Kim Tỏa and Tướng Tinh. Resets the pet to Lv 1, locks baseline stats, and multiplies future stat growth.
  - Example: Base Pet +2 ATK per level becomes RB1 Pet +3.5 ATK per level.
- Tái Sinh (RB2): requires Mê Tả. Stat growth increases to +5 ATK per level. Unlocks ultimate signature skill milestones at Lv 60 and Lv 100.

## 3. Catching & Scout Target Logic

- "Kỳ Ngộ" encounter system runs during AFK farming.
- Scout Target: after farming 100 waves in a zone, a 100% encounter triggers with that zone's signature pet (for example Ba Đậu Yêu, Tống Dũng, Trương Giác).
- Catching minigame: reduce target HP below 30%, then throw Net / Bắt Cóc. Success rate = f(Charisma, Level Difference).
- Loyalty (Độ Trung Thành): pets start at 60 to 100 loyalty. Falling in battle or lacking food (Bánh Bao, Đùi Gà) reduces loyalty. Below 60, a pet may disobey or flee. Balanced gently to keep idle flow.

## 4. Character Progression & Classes

- Progression path: Base Character -> Chuyển Sinh (RB1) -> Tái Sinh (RB2).
- RB2 branches: 4 Base Classes and 2 Advanced Alignments.
  - Bá Vương (Berserker): physical burst and cleave.
  - Hiệp Khách (Swordsman): speed / Agi assassin and combo initiator.
  - Hiền Sĩ (Scholar): intellect, magic AOE, crowd control.
  - Tiên Nhân (Immortal): support, healing, buffs, revive.
  - Advanced Alignment Nhập Tiên (Quang / Light): holy burst, resistance, celestial shields.
  - Advanced Alignment Nhập Ma (Ám / Dark): drain, curses, chaos, taboo debuffs.

## 5. Multi-Element Skill Matrix (Ngũ Hành & Ngoại Đạo)

- Core elements:
  - Địa (Earth): tank, control, Kết Giới (barrier), Kính.
  - Thủy (Water): heal, freeze, dispel, revival.
  - Hỏa (Fire): raw burst, AOE, Cuồng Bạo (berserk).
  - Phong (Wind): speed / Agi, stealth, shrink, gale.
- Cross-element learning (Ngoại Đạo): characters may learn skills of other elements, but pay an SP cost penalty and suffer an elemental synergy deficit. This encourages tactical counter-builds.

## 6. Triệu Hoán Thuật (Summon the Four Guardians)

Core summon gauge / ultimate mechanic:
- Địa: Nham Quái (Cự Nham). Ground slam AOE stun and defense wall.
- Thủy: Nữ Thủy Thần (Thủy Thần Nương Nương). Tidal cleanse, team-wide heal, protective mist.
- Hỏa: Phượng Hoàng (Hỏa Phượng / Chu Tước). Screen-wide firestorm burst with burn.
- Phong: Thanh Long. Divine dragon cyclone, massive wind slash, enemy Agi debuff.

## 7. Mix Đồ (Bàn Mix Dã Ngoại) & Ép Lông Thuộc Tính

- Bàn Mix Đồ: freeform item crafting from dropped raw materials (gỗ, da, khoáng thạch, vải). High-risk, high-reward recipes for secret gold equipment, or failure into tro tàn (ash).
- Ép Lông: Elemental Feathers augment weapon and armor stats from +1 to +10 (ATK, DEF, AGI, INT).
- Khảm Tâm: socket Tâm Ba Đậu Yêu or Tâm Trương Giác for unique passives (lifesteal, counter, SP regen per turn).

## 8. Chợ Trời (Marketplace) & Ba Đậu Yêu Vận Tiêu

- Sạp Hàng Ba Đậu Yêu: offline, player-driven market in Lạc Dương. Trade pets, feathers, and rare ores using Gold Beans or Copper Coins.
- Ba Đậu Yêu Vận Tiêu: dispatch Ba Đậu Yêu caravans between cities. Chance of bandit ambush, or rival players escorting or raiding, for server-wide interaction.

## 9. Party / Formation (1 Char + 4 Pets)

- Golden ratio: 1 main character + 4 pets / tướng (5-slot battle grid). Fits the portrait screen without cluttering pixel silhouettes.
- Quân Đoàn Trảm Tướng (multiplayer raids): 3 to 5 players group up, each contributing 1 Char + 1 Vanguard Pet (10-unit frontline) to face epic raid bosses (Đổng Trác, Lữ Bố).

## 10. Progressive 4-Stage Unlock (Lộ Trình Tịnh Tiến)

- Stage 1, Nhập Môn (Day 1, Lv 1-30): pure idle fun, basic catching, 4 basic elements, story chapters. No overwhelming systems.
- Stage 2, Định Hình Lối Chơi (Day 3 to Week 2, Lv 31-80): Bàn Mix Đồ, Agi Tuning and Combo, Vận Tiêu and Marketplace, Tháp Thí Luyện (40 floors).
- Stage 3, Bứt Phá Chiều Sâu (Week 3 to Month 2, Lv 81-150): RB1 Chuyển Sinh, Triệu Gọi 4 Thần, Quân Sư and Trận Pháp, Ép Lông and Khảm Tâm.
- Stage 4, Endgame & Xã Hội Hóa (Month 3+): RB2 Tái Sinh (4 classes plus Quang / Ám), Ngoại Đạo skill builds, Công Thành Chiến, Vũ Khí Chuyên Dụng Tướng (Thần Binh).

## 11. Quân Sư, Bát Quái Trận Pháp, Thần Binh & Công Thành Chiến

- Quân Sư: equip Gia Cát Lượng, Chu Du, or Tư Mã Ý in the advisor slot for team passive auras.
- Trận Pháp: Bát Quái, Bạch Hổ, Chu Tước, Phong Thất formations that modify grid stats.
- Thần Binh: signature legendary weapons (Thanh Long Yển Nguyệt Đao, Bát Xà Mâu, Phương Thiên Họa Kích) that unlock hidden animations and damage multipliers.
- Công Thành Chiến (GvG): siege battles for iconic capitals (Lạc Dương, Hứa Xương, Thành Đô) with gates, council chambers, and territory taxation.

## 12. Technical Architecture

- Client: PixiJS 8.22.0, wasmoon 1.16.0 (Lua 5.4 runtime for TS skill scripts), Vite.
- Server: Kotlin / Java high-throughput battle engine, Exposed ORM, H2 / PostgreSQL.
- Binary asset pipeline: reverse-engineer legacy TS .dat files into web-friendly JSON and sprite sheets.
- Combat mechanics: frame-perfect Agi Tuning Patch. An Agi delta under 5 triggers unison combo attacks.
