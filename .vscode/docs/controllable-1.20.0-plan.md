# Executive Summary

## Project

**Forge-Only Local Backport of Controllable from Minecraft 1.20.1 to Minecraft 1.20.0**

## Objective

Produce a maintainable local backport of **MrCrayfish's Controllable** for **Minecraft 1.20.0 (Forge 46.x)** by adapting the existing **`multiloader/1.20.X`** development branch. The goal is to preserve all controller functionality while minimizing divergence from upstream, resulting in a clean patch set that can be easily rebased onto future upstream fixes if desired.

Unlike a traditional fork that introduces new features or architectural changes, this project is intentionally scoped as a **compatibility port**. Every effort should be made to preserve the original implementation, changing only what is necessary to restore compatibility with the earlier Minecraft and Forge APIs.

---

## Scope

This project is limited to the **Forge implementation only**.

The following are explicitly **in scope**:

* Minecraft **1.20.0**
* Forge **46.x**
* Existing controller functionality
* SDL integration
* Controller mappings
* GUI navigation
* Virtual cursor
* Inventory interactions
* Recipe Book integration
* Rumble support
* Optional JEI/EMI/REI compatibility where practical

The following are **out of scope**:

* Fabric
* NeoForge
* Adding new controller features
* Gameplay changes
* Performance optimizations unrelated to compatibility
* Code modernization unless required for the backport
* Publishing infrastructure or CI improvements

---

## Design Philosophy

The preferred implementation strategy is:

1. Preserve upstream source whenever possible.
2. Minimize code churn.
3. Fix compatibility through version-specific adaptations rather than refactoring.
4. Let compiler and Mixin failures drive implementation work instead of speculative edits.
5. Keep the resulting diff as small and reviewable as possible.

The project should remain recognizable as the upstream codebase with a focused compatibility layer rather than becoming an independently maintained fork.

---

## Expected Technical Challenges

Based on inspection of the repository, the highest-risk areas are:

1. Forge API version differences (46.x vs 47.x)
2. Minecraft mapping changes between 1.20.0 and 1.20.1
3. Mixin injection target changes
4. Optional dependency version compatibility
5. Build configuration and dependency resolution

The core controller implementation, SDL integration, and runtime architecture are expected to require little or no modification.

---

## Success Criteria

The project will be considered complete when the backported Forge build:

* Builds successfully without warnings indicative of compatibility issues.
* Loads correctly under Minecraft 1.20.0.
* Detects controllers reliably.
* Supports all primary gameplay controls.
* Preserves virtual cursor functionality.
* Maintains GUI navigation and inventory behavior.
* Preserves controller bindings and configuration.
* Supports rumble where available.
* Passes functional regression testing against the original 1.20.1 release.
* Introduces the smallest practical deviation from the upstream `multiloader/1.20.X` branch.

---

## Deliverable

The final deliverable will be a **Forge-only local compatibility branch** targeting **Minecraft 1.20.0**, consisting of a minimal, well-documented patch set that backports the latest stable 1.20.x Controllable implementation while preserving upstream architecture, behavior, and maintainability.

## Full local backport plan for the Forge build

### 1) Freeze a clean baseline

Start from the tagged 1.20.1 Forge release you can build locally, and make a dedicated branch for the backport. Keep the first attempt as a pure version-port branch; do not mix in feature work.

### 2) Retarget the version matrix in one place first

Update `gradle.properties` first, because this repo centralizes the important version knobs there. The key values to retarget are `minecraft_version`, `forge_version`, `forge_loader_version_range`, `forge_version_range`, `minecraft_version_range`, and the dependency coordinates for Framework, JEI, EMI, REI, Cloth Config, and Architectury. The current tag is hardcoded around 1.20.1 and Forge 47.x, so this is the real “port switch.”

Practical order:

1. Change `minecraft_version` to `1.20`.
2. Set Forge to a 1.20-compatible 46.x line.
3. Change the Forge dependency ranges so the mod declares support for the 1.20.x target you actually want to ship.
4. Swap any dependency coordinates that are pinned to 1.20.1-only artifacts.

Do not guess the exact third-party artifact versions from memory. Let Gradle resolve them or look them up against the 1.20 line you intend to support.

### 3) Update Forge metadata and build wiring

Then adjust the Forge-side metadata so the package actually advertises the new target cleanly.

Files to check:

* `forge/build.gradle`
* `forge/src/main/resources/META-INF/mods.toml`

The Forge build already expands `project.properties` into `mods.toml`, and the Forge module already pulls in the shared common code plus Forge-specific mixins. So this should mostly be property changes rather than structural edits.

### 4) Build immediately and let the compiler/mixin processor show the true scope

Once the version properties are changed, run the Forge build right away. This is the step that tells you whether the backport is “small mapping cleanup” or “several mixin targets moved.”

The most likely first failures are the Forge-only mixins that target internal Minecraft methods or render flow:

* `ForgeMinecraftMixin` injects into `Minecraft`’s `lambda$new$4` path.
* `ForgeGameRendererMixin` injects into `GameRenderer.render`.
* `ForgeGuiMixin` redirects `ForgeGui.renderPlayerList`.
* `ForgeRecipeBookPageMixin` modifies tooltip rendering in the recipe book.
* `KeyMappingMixin` overrides Forge’s `isActiveAndMatches`.

The common-side mixins are the other likely drift points because they hook vanilla input/render/container behavior:

* `MinecraftMixin`
* `GameRendererMixin`
* `ContainerScreenMixin`
* `MouseHelperMixin`
* `OptionsMixin`
* `RecipeBookPageMixin`
* `LocalPlayerMixin`

### 5) Fix mixin targets in this order

Work from highest-confidence to lowest-confidence:

First, the Forge bootstrap mixin:

* `ForgeMinecraftMixin` is a strong candidate for a target-name change between 1.20 and 1.20.1 because it injects into a synthetic lambda method. That kind of target is fragile across minor versions.

Second, render flow:

* `ForgeGameRendererMixin` and the shared `GameRendererMixin` both attach to `render` and local state around cursor coordinates and overlay drawing. Those are the next most likely places where local variable layout or call order changes.

Third, UI/input hooks:

* `ForgeGuiMixin`, `ForgeRecipeBookPageMixin`, `ContainerScreenMixin`, `MouseHelperMixin`, and `OptionsMixin` are all the places where controller behavior is actually visible to the player. These are usually straightforward ports, but if a signature or method name moved between 1.20 and 1.20.1, this is where you will see it.

Fourth, integration mixins:

* JEI/EMI/REI compatibility is optional by design in the mod metadata and build files, so if any of those dependency lines become painful, temporarily disable the optional integrations and get the core Forge build green first. The repo already separates these as optional dependencies.

### 6) Keep SDL/native packaging untouched unless it proves necessary

Do **not** start by touching `controllable-sdl` or any native packaging. The Forge build already jars that library and the init path does not branch on Minecraft version. If the backport fails, it will almost certainly fail in versioned mappings or mixin targets before it fails in SDL.

### 7) Run a targeted smoke-test checklist

After you get a successful build, test the behaviors that the mixins are meant to protect:

* controller detection and manager init
* virtual cursor movement
* pause suppression when a controller is connected
* attack/use and key-binding overrides
* inventory quick-move behavior
* recipe book quick-craft rendering
* player list / overlay rendering
* rumble on damage
* JEI/REI mouse-position handling if those integrations are enabled

## Files I would expect to touch

`gradle.properties`, `forge/build.gradle`, `forge/src/main/resources/META-INF/mods.toml`, and then whichever of these fail at build time:
`forge/src/main/java/com/mrcrayfish/controllable/mixin/client/ForgeMinecraftMixin.java`,
`ForgeGameRendererMixin.java`,
`ForgeGuiMixin.java`,
`ForgeRecipeBookPageMixin.java`,
`KeyMappingMixin.java`,
plus the shared mixins in `common/src/main/java/com/mrcrayfish/controllable/mixin/client/`.

## My read on effort

This is **not** a rewrite. It is a **version-port with mixin cleanup**, and the Forge-only path keeps the scope contained. The main unknown is how many internal method names or signatures shifted between 1.20 and 1.20.1; the first compile will answer that quickly. The code already isolates the risky areas well enough that a local backport is a realistic project.
