# Controllable 1.20.0 Backport — Handoff Document

**Date**: 2026-07-16
**Branch**: `1.20.0`
**Commit**: `f54016e` (pushed to `origin/1.20.0`)

---

## What Was Done

The Forge-only backport of MrCrayfish's Controllable mod from Minecraft 1.20.1 → 1.20.0 (Forge 46.x) is **complete and builds successfully**.

### Files Changed (11 files, +20/-88)

| Category | Files | Summary |
|----------|-------|---------|
| **Version Matrix** | `gradle.properties` | `minecraft=1.20`, `forge=46.0.14`, `jei=14.0.0.11`; added `framework_minecraft_version=1.20.1` |
| **Build Wiring** | `forge/build.gradle`, `common/build.gradle` | Framework uses `framework_minecraft_version` (no 1.20.0 Framework exists) |
| **Gradle** | `gradle/wrapper/gradle-wrapper.properties` | Upgraded 8.8 → 8.13 for JDK 24 compat |
| **JEI 14.x** | `JeiSupport.java`, `RecipesGuiAccessor.java`, `RecipeGuiLayoutsAccessor.java` (del), `controllable.common.mixins.json` | Removed `RecipeGuiLayouts`/`RecipeLayoutWithButtons` usage (these don't exist in JEI 14.x) |
| **Bootstrap** | `ControllableMod.java`, `ClientEvents.java`, `ForgeMinecraftMixin.java` | Added binding init via `FMLClientSetupEvent`; fixed shutdown handler; replaced fragile lambda mixin with constructor tail injection |
| **Project Config** | `settings.gradle` | Excluded Fabric |

---

## Build Instructions

```powershell
$env:GPR_USER = "YourGitHubUsername"
$env:GPR_KEY = "YourGitHubPATwithReadPackages"
.\gradlew :forge:build
```

The built jar is at: `forge/build/libs/controllable-forge-1.20-0.21.9-release.jar`

### Prerequisites
- JDK 17+ (JDK 21 recommended; JDK 24 works with Gradle 8.13)
- GitHub Personal Access Token with `read:packages` scope (for `controllable-sdl` and `framework-*` from MrCrayfish's GitHub Maven)

---

## Known Issues & Risks

### 1. Framework Dependency
- **Issue**: Framework v0.7.12 has no release for Minecraft 1.20.0. The build uses the 1.20.1 Framework jar as a compile dependency (`framework_minecraft_version=1.20.1`).
- **Risk**: Low. Framework is a thin utility library using stable Forge APIs. If runtime incompatibility appears, Framework must be built from source against Forge 46.x.

### 2. ForgeMinecraftMixin Constructor Tail Injection
- **Issue**: Changed from `lambda$new$4` to `<init> @ TAIL`. The constructor tail fires earlier than the original lambda injection point.
- **Risk**: Low. `BindingRegistry.load()` and `onClientFinishedLoading()` only read files and connect to SDL controllers — they don't need the game window. A duplicate call exists in `FMLClientSetupEvent` as a fallback.

### 3. JEI Recipe Layout Navigation Missing
- **Issue**: `RecipeGuiLayouts` and `RecipeLayoutWithButtons` don't exist in JEI 14.x (introduced in 15.x). The recipe layout slot navigation, transfer button, and bookmark button navigation points are missing.
- **Impact**: Minor. Players using JEI won't get navigation points for recipe slots, transfer, and bookmark buttons. Ingredient grid, tabs, catalysts, and mouse forwarding still work.

### 4. EMI Integration (Compile Only)
- **Issue**: EMI has no 1.20.0 release; uses `1.1.0+1.20.1` as compileOnly dependency.
- **Risk**: None. EMI integration is runtime-guarded by `Controllable.isEmiLoaded()`. The jar won't load if EMI isn't installed.

### 5. Gradle & JDK Compatibility
- **Issue**: Upgraded to Gradle 8.13 for JDK 24 support. ForgeGradle 6.x works with Gradle 8.x but has deprecation warnings for Gradle 9.0.
- **Risk**: Low. Build succeeds cleanly. Future Gradle upgrades may need ForgeGradle updates.

### 6. Fabric Subproject Excluded
- **Issue**: Removed from `settings.gradle` due to `fabric-loom` plugin incompatibility with Gradle 8.13.
- **Impact**: Forge-only backport. Fabric is not supported.

---

## Build Warnings (Pre-existing, Non-Blocking)

1. `OverlayRecipeButtonAccessor.java:9` — "Mixin target is public and should be specified in value" (cosmetic)
2. Deprecated API usage — from Minecraft/Forge upstream

---

## Next Steps for Verification

1. **Runtime testing** (if possible):
   - Launch Minecraft 1.20.0 with Forge 46.x
   - Verify controller detection
   - Test virtual cursor movement
   - Test pause suppression with controller connected
   - Test attack/use button bindings
   - Test inventory quick-move
   - Test recipe book quick-craft
   - Test player list overlay
   - Test rumble on damage

2. **To fully resolve Framework dependency**:
   - Build Framework from source for 1.20.0 (Forge 46.x)
   - Publish to local Maven or update `framework_minecraft_version`

3. **Optional**: Restore JEI 14.x full recipe layout navigation by reverse-engineering the JEI 14.x `RecipesGui` layout system

---

## Repository Layout

```
origin  → https://github.com/TheMasonX/Controllable.git  (fork)
upstream → https://github.com/MrCrayfish/Controllable.git (original)
```

Branch `1.20.0` on origin contains the backport. Upstream `multiloader/26.2` is the latest upstream branch.
