# Satisfactory Plus modules

Each optional pack lives in `DataForge/<PackRef>/pack.yml`. SatisfactoryPlus and the pack prerequisites must be installed. Keep matching mod versions on all multiplayer peers.

`SFPSlugMutations` provides the default-enabled `SlugMutations` module and requires SatisfactoryPlus, KLib and KModelLib. The module randomly distributes all seven Power Slug colours across uncollected locations once, including in older saves. Collected slugs stay gone. With at least 35 locations available, each colour gets at least five. The remaining draws use an 8:2:1 weighting per colour. Blue, Yellow and Purple each have weight 8, White and Lime each have weight 2, and Turquoise and Red each have weight 1. Each wild slug gives two DNA capsules of its own colour. Slug research unlocks four Craft Bench recipes for eggs and four Assembler recipes for Power Fragments. DNA extraction recipes are no longer included. The pack reference and module ID remain unchanged for existing saves.

`SFPAddonWaterDam` provides the default-enabled Water Dam module. It contains a Delivery node, registration of the existing RefinedPower dam recipe, per-section construction costs and the building description. The node directly unlocks construction and waterfall-site scanning. One pack-level selection condition gates the content; its declaration remains discoverable when disabled.

Existing saves adopt newly installed default-enabled modules unless explicitly declined. A node whose recipe and scanner unlocks are already owned completes without payment or another item reward. If the module is disabled and the save is written, its unregistered recipe can be purged; enabling it again can make the node available for another normal completion and Somersloop reward. This behavior is accepted.

No third-party image files are bundled: the module references the dam texture already used by RefinedPower's descriptor. Install a SatisfactoryPlus version supporting Unreal texture object-path module icons.
