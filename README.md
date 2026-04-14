# Costa Rica Bribri & Cabecar Ceremonial Woodcarving Techniques Registry

On-chain registry of real, documented Bribri and Cabecar ceremonial woodcarving techniques from Talamanca, Costa Rica.

This contract records:

- Ceremonial staff carving used by awá / sukia
- Ritual mask carving in balsa and other woods
- Zoomorphic figures (jaguar, birds, serpent motifs)
- Use of cedar, laurel, balsa and natural pigments (achiote, charcoal, clay)
- Cosmological and ritual uses documented in Bribri and Cabecar ethnography

Communities include:

- Amubri
- Shiroles
- Coroma
- Sepecue
- Other Talamanca Bribri and Cabecar communities

---

## Contract

Deployed on Base:  
`0xd6d2cf6adb727bdce78bb6f5695210c21de04a5a`  

🔗 https://basescan.org/address/0xd6d2cf6adb727bdce78bb6f5695210c21de04a5a#code

---

## Interface

solidity

recordTechnique(
  string region,
  string community,
  string techniqueName,
  string materialType,
  string culturalNote,
  string ritualUse
);

voteTechnique(uint256 id, bool like);

totalTechniques();

---

## Purpose

This registry preserves documented Bribri and Cabecar ceremonial woodcarving knowledge and ritual techniques on-chain.
