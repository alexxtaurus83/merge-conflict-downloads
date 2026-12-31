# Changelog

Technical notes for engineers: what changed in the code of each version. The source code is not in this repository.

## [1.4.7] - 2026-12-31

- Match start: the blocks of the game screen are printed from the top down and the board lands with a shake (`MatchIntroFx`, `MatchIntro.shader`, `attax_build_match_intro`). Offline one of three looks at random (squares, rows, line) and the board opens behind a blue wave; online the whole screen is one sheet and the wave runs at the landing. The light follows the real shapes of the screen (`CanvasShapeCapture`). Not on restart, with "Shakes and flashes" off or on Low graphics; a tap skips it.
- Match start: voids, blocked cells and starting chips appear at the same time (`AtaxxAnimationsService.PlayBoardFill`), not one after another.
- The match clock starts after the whole start animation, not before it (`MatchTimerService`).
- The code rain behind the board falls 1.5 times slower, so its small letters move like those behind the result banner (`DigitalRainPresets` `timeFactor`).
- Clean-up after a PVS-Studio run: the two online reconnect scenarios now really reconnect (`DropAndRecover` passed without it); an abandoned online connection attempt no longer hides its error; tests that could pass without checking, dead code and undisposed `SerializedObject`s in editor tools are fixed; `Tools/pvs-studio.pvsconfig` leaves plugins and four noisy rules out of the next report.
- Browser: the main menu no longer shows Rate us, which did nothing there (`RatePromptRules.ShowsRateButton`).
- Tooling: the Kilo guard (`.kilo/plugin/attax-guard.ts`) can switch each gate off in `.kilo/attax-guard.json` and reads its memory hint from there; no change in the game.
- Docs: the public articles, their pages, scripts and writing skills moved from `docs/articles` and `.agents/skills` to the portal repo (`evialdevportal/articles`); no change in the game.
- Docs: the public game description no longer lists AI vs AI, a mode only the developer can open; no change in the game.
- The Unity Editor no longer records or sends gameplay telemetry (`TelemetryService.BeginSession`); the `sendInEditor` switch is gone. Builds send it as before.
- CI: an Android run without a build type makes the test build and then, if it succeeded, the release build (`build_type: both`). The VM starts the runner again for the second job (`ci/runner/second_job.sh`). `versionCode` is now the run number x 2, a release adds 1.

## [1.4.6] - 2026-12-29

### Added
- The game asks before it closes: Exit on Windows, Back on Android and Escape on the main menu (`StartMenuLogic.QuitGame`, tag `quit-game`).
- Browser: an Exit button on the main menu. It saves and opens the itch.io page of the game again, which ends full screen; on other sites it opens `closed.html` of the WebGL template (`WebGlPageBridge.Leave`).
- Vibration in three more places: the energy of your action reaches the tank, a name finishes decoding in the campaign, an online match is found.
- Settings > General has **About** (`AppPopup.About`): studio logo, version and links to the website, contact, privacy policy and terms on evial.dev in the game language; Android and iOS add `?app=1` to the website and contact links.
- **Licenses** popup (`AppPopup.Licenses`), readable offline: `Assets/Jsons/third-party-licenses.txt`, written from the portal's list and texts by `attax_licenses_import`.
- The loading screen shows the Evial Games logo at the bottom. The scene objects are built by `attax_build_about`.

### Changed
- Vibration uses RichHaptic 0.1.0 (MIT) instead of NativeHaptics (LGPL); `RichHapticAdapter` keeps the length and strength of our Android pulses.
- The interface font is JetBrains Mono (`JetBrainsMono-UI SDF`, `JetBrainsMono-UI-Bold SDF`, same GUIDs) instead of Consolas, whose license does not allow it in a game. The face scale 0.9162 keeps the width and line height of every text. The falling code of the ByteCode tanks uses it too.

### Removed
- `IosXcodePostprocessor`: RichHaptic links CoreHaptics itself.
- `THIRD-PARTY-NOTICES.md`: the licenses are a page of the portal now (`/<lang>/merge-conflict/licenses/`).

## [1.4.5] - 2026-12-29

### Changed
- Graphics quality Low also turns off CRT and the blur behind popups; the dark backdrop of each popup stays (`PostProcessingHelperService.SetHighQuality`).
- CRT always runs at 100% on High. The Signal Glitch of the Defeat popup stays on High and is off on Low.
- `run_windows_il2cpp_build.ps1` publishes the MSI of a release build only to the public downloads repository, and the MSIX only to this one. The MSI of a test build stays on the PC.
- Settings: Graphics quality is locked during a match like Language, Hero and Classic story (it was accepted and applied only after the match). A tap on a locked row shows a toast (`PlayerSettingsLogic.RefuseDuringMatch`), and the rows unlock when the match ends while the popup is open.
- ByteCode collection is livelier: codes and energy icons pop out, circle the chip and fly on their own arcs with different speed, size and tilt; hex digits keep changing (`_Live` in `CodeStream.shader`, values in `CollectSettings`). Arrival and payment times are the same.

### Removed
- Settings > Graphics: the Screen effect and Screen effect strength rows, their saved fields, and the RF Interference and Phosphor Afterglow effects with their per-camera history texture. Old saves load; the two fields are ignored.
- The Windows Mono pipeline: `windows-build.yml`, `run_windows_build.ps1`, `WindowsCiBuild` and the `windows` platform of the runner scripts. Windows builds are IL2CPP now.

### Fixed
- `run_windows_il2cpp_build.ps1` builds the newest `develop` from GitHub by default. The old default, `HEAD`, rebuilt the commit of the last build.

## [1.4.4] - 2026-12-28

### Added
- Three Russian publication drafts covering both storytelling modes and the full game.
- Cloud save file: `campaignChangedAtUtc`, the time of the last campaign change. The format version stays 1; older games ignore the field.
- `TweenSlot`, `TweenGroup.TrackWithRelease`, `ReloadScreen` and `HeroSpriteFeed.For` replace repeated tween, pool and loading-screen code.
- `.agents/redpolitika.md`: house style of the Russian and English texts.
- Android: a signed-out player is asked once on the menu whether to sign in (`SignInPromptService`). Platforms with their own question (Game Center) or without a sign-in ask nothing.
- Windows: the copy from the Microsoft Store asks the Store for updates and blocks until the player updates, as on phones (`MicrosoftStoreUpdateSource`). The MSI copy asks nothing. The Rate button and the rating question work in the Store copy.

### Changed
- All eight string tables edited in English and Russian for both text modes: active verbs, contractions, sentence case, and errors that name the event and the next step.
- Classic Russian first-capture line is neutral now, "ПЕРВЫЙ ЗАХВАТ", with a new voice clip (`vo_announcer_classic_first_strike_ru.wav`).
- ByteCode collection in Classic mode throws the energy icon of the tank, light blue or red by side, instead of the "0x4F" codes (`_Icon` and `_IconTex` in `CodeStream.shader`); Engineer keeps the codes.
- The Red capture lightning is 1.5 times thicker (`LightningSettings.CaptureStyle`).
- `IPlatformProgressService` also gives the account id, the account name and their source, so a new store needs one class; the platform checks in `DisplayNameSelection` and the progress provider are gone.
- Achievement texts use the words of the game (opponent, skill, противник, умение).
- Addressables group `ProductThemes` is one bundle instead of 128, on every platform.
- CI launchers return after dispatch, keep separate SSH logs and check runner startup every 10 seconds.
- CI reads respect GitHub rate limits and reuse release assets when checking public downloads.
- Project Auditor cleanup: replaced `System.Linq` queries across runtime and startup scripts with direct loops, sorting and spans, switched `ShaderFxGraphic.SetSource` from `shaderKeywords` to `enabledKeywords`, removed cold boxing in version/snapshot formatting, enabled URP 2D shader variant stripping, and capped the Android adaptive icon layers at 512.
- Graphics quality Low also turns off Bloom and film grain. Phone browsers draw at 2x resolution at most.
- AI: a table entry needs 24 instead of 40 bytes and the board is not copied per root move; `MoveParityTests` in AttaxShared pins the same moves.
- Less work per frame: no 49 unused objects at start, rain text and ability tiles are refreshed only when they change.
- Telemetry on WebGL sends through the same REST client as the rest of the game.

### Removed
- Dead code found by the audit: tutorial trigger engine and target click, unused dialogue parts, on-screen debug log, unused playtest members and localization keys, finished one-shot scene builders, package installers, the graphics migration from before 1.0.
- Package `com.coffee.ui-particle`, three empty Addressables groups, the entries `BoardCell`, `BoardGraphNode` and `FxReviewIcon`, and eight unused assets.
- Orphaned `MonitoringSettings.asset` and `SaveablePrefabs.asset` from `Assets/Resources/`.

### Fixed
- Android: a copy that Google Play did not install has no Google features and never opens a Google window (`GooglePlayInstall`). The Play Games SDK started by itself before the game; `GooglePlayCopyInit` starts it now, only in a copy from Google Play.
- Android: the public APK did not start without a Google account, because Google Play adds an installer check to the APK it signs. The public APK is now our own, from the same build; the old one must be uninstalled first.
- Android: Play Games no longer asks a player without a profile to create one at the start (`SUPPRESS_GAME_PROFILE_CREATION`).
- Sound effects kept playing after the game lost focus: focus ducking covers the six one-shot voices too, and the web build also listens to the page visibility events.
- The last sounds of a match played on over the menu: `ClearToMenu` stops them.
- Board effects drew their gap light and the Final Round twinkle outside the board and over void cells: the shader gets the board origin and a mask of the existing cells.
- ByteCode codes were hidden behind some cells on their way to the tank: the mesh told the canvas an area of one cell instead of the whole flight.
- Builds made with `-nographics` had no blur behind popups: `m_StripUnusedPostProcessingVariantsAndResources` stays off, because the check finds no blur support without a graphics device.
- Cloud save: a match that changed only counters made an older campaign the newer one, and it could replace the campaign of another device.
- Cloud save: the number of used skills was not counted again after a merge.
- Online: after a return from the background with a failed resync the board could stay half drawn. A game end that arrives after a missed update is shown at once.
- Online: reconnecting waits longer after every failed try instead of trying without a pause.
- WebGL: a switch to another tab was reported as an abandoned match; only leaving the page is.
- ByteCode: the 3 s recovery timer of an earlier move could cut the codes of the next move.
- Campaign: a live config with a lower hint limit no longer takes hints away; research keeps its length after the device clock is set back; a save of another version is backed up before the campaign starts over.
- CI: the local Windows build cleans its worktree before it switches commits; a file left by the last build stopped it.
- Loading warnings stay for 3 s with translated text; research messages wait until the menu shows.
- Two quick taps on a locked board no longer leave the card shifted. A music change during a fade no longer changes the volume of the new track.

## [1.4.3] - 2026-12-27

### Added
- ByteCode collection: `CodeStreamFx` with `CodeStream.shader` throws 10 "0x4F" codes out of every captured chip and 5 out of a mark, one mesh per cell. The balance rises with every code (`ByteCodeService.SettlePart`); the total time stays 1.46 s. `CollectSettings.codesPerChip` is the one number for the amount of codes.
- Marks on the board are drawn by `BoardMark.shader` (`BoardMarkView`): a locked cell for Blue, a glitch bug for Red, each with its own way to appear, rest and leave. `MarkerEffects` works with an `IMarkerLook`; the BUGS tray keeps its look (`PixelMarkerLook`).
- `EffectsLevelRules.MobileFrameRate` sets the phone frame rate with the graphics quality: 60 fps on High and 30 on Low, or the lowest rate that divides the screen refresh rate (`Screen.currentResolution.refreshRateRatio`) and is not below 60 or 30 (60 Hz 60/30, 90 Hz 90/30, 120 Hz 60/30, 144 Hz 72/36). `EffectsLevelService` sets it again when the game gets the focus back. Windows follows vSync, the web build follows the browser. `Time.fixedDeltaTime` is unchanged: nothing uses FixedUpdate or physics.

### Changed
- Graphics setting "Board effects" is now "Graphics quality" with High (default) and Low. A stored 0 (Automatic) becomes High.
- Toggle "Screen shake" is now "Shakes and flashes", saved as `reduceMotion` (true = off) instead of `disableBugArrivalScreenShake`. An old true is carried over by `GraphicsSettingsMigration.ReadLegacyShakeOff`. Off stops the board shake, the full-screen glitch, the hit shake, the colour split and lightning flash of single chips, the bug slot shake, the skill card spin and end shake, the flicker and glitch of big titles and the Defeat window flicker. Lengths and callbacks stay the same.

### Removed
- `ImageDOCrossfade` with its pooled prefab `FxCrossfadeImage`: where no digital side change is drawn (very fast AI matches), the chip swaps its picture in the middle of the shake. Mark sprites `ai-agent-mark` and `engineer-mark` with their Addressables entries.
- Automatic level with its 26 fps rule (`EffectsLevelRules.LowBelowFps`) and the device mark `attax.effects.auto_low`. `MatchFrameRateService` only writes the log of test builds now.

### Fixed
- Soft Glow (`CrtRendererFeature.AfterglowFrameScale`) depended on the frame rate: its trail fades by time now, so it has the same length at 30 and 60 FPS.

## [1.4.2] - 2026-12-27

### Added
- Promo videos (Editor only): Evial Games logo at the end and watermark on every movie, gameplay footage with the 1.4.2 effects (the older footage is removed), landscape 1920x1080 movie `human_vs_ai_wide_28s` for the Microsoft Store.

### Changed
- Chips captured by Blue change sides block by block (`BoardFxChipMode.Blocks`), like chips captured by Red. The strikes and sounds stay as they were.

### Fixed
- Captured chips were drawn off the centre of their cell while they changed sides: the hit shake moves the chip's image and could still run when `ChipReveal` placed the drawn chip. The shake now ends first (`ChipFx.StopShake`).
- Captures of 3 and more chips: the board shook, but the chips that change sides are drawn on `FxLayer`, which stood still. They were drawn up to 3.5 units off their cell and jumped back at the end. `BlockedDropFx.ShakeBoard` now moves the effect layer with the board.
- Memory in a match rose from 40 MB to about 700 MB and stayed there: every search worker (one per core, one set for the AI and one for hints) held a 40 MB table. `CreateEngine` now asks for 2.6 MB tables (`AIEngineConfig.TableEntries`, new in AttaxShared). The AI plays the same moves (`SearchTableSizeTests`).
- Memory after a match: the AI search tables of finished matches stayed until the next garbage collection, which does not run while nothing allocates. `AtaxxGameManagerLogic.FreeSearchMemory` collects once after the engines of a match are released.

## [1.4.1] - 2026-12-27

### Added
- `ci/windows/check_msi.ps1`: the packaging fails when the MSI could not update an installed game.
- Developer settings checkbox "FPS Counter" (Graphy, `FpsCounterService`) for the Editor and test builds; release builds never show it.
- Release builds check that the public downloads repository holds only its two files and three documents (`downloads_repo.sh check`).

### Changed
- Tests in the Editor never use the live server (`EditorLiveServer`, was `GameConfigEditorRequests`), and their online server runs in Development mode. Normal Play in the Editor stays on production.

### Fixed
- 17 layout scripts ignored size changes in release builds, because Unity could not find their renamed `OnRectTransformDimensionsChange`: wide ByteCode tanks, window and browser resize, safe area.
- The MSI finds an installed version of either scope and updates it in its folder, for the same users. Before, 1.4 was installed beside 1.3.2.
- Skill callout glow drawn 10 units outside the card.
- `ci/start_runner.ps1` waits for a closing runner, tries twice, and stops when none is online.

## [1.4] - 2026-12-27

### Added
- Cloud save on Android (`CloudSave/`, Google Play Saved Games): campaign, counters, achievements and a few marks; read at startup (load step 65, 3 s limit), a later answer is applied in a calm moment, every upload reads and merges first. iOS, Windows, WebGL and the Editor have an empty backend.
- Windows: Exit button in the main menu, Graphics setting Full screen / In a window / Phone window (`WindowModeService`, `WindowSizeRules`), resizable window that fits the layout again (`ResponsiveLayoutService.Refit`).
- Rating question after a finished product, until the player has rated; the tutorial product does not ask (`RatePromptService`); store links behind `Base/StoreRating` for Google Play, App Store and Microsoft Store.
- MSIX package: Russian resources and the Store tile sizes.
- Average frame rate of each match in the log of test builds (`[FrameRate]`, `MatchFrameRateService`).
- `attax_build_desktop` builds and wires the Windows controls.
- 17 shader effects for moves, captures, skills, freeze and Final Round (`Animations/BoardFx/`, `Shaders/BoardFx/`), pooled quads and spark meshes; chips appear, leave and flip under them (`ChipReveal`).
- Graphics setting Board effects: Automatic / High / Low (`EffectsLevelService`); Automatic goes to Low for good on a phone whose match averages below 26 fps.
- `attax_build_board_fx`, `attax_fx_preview`.
- Release builds publish the Play-signed APK and the MSI in the public repository `merge-conflict-downloads` (`ci/downloads_repo.sh`, input `public_download`).

### Changed
- `PlayGamesSettings.asset` is built into Android only (`PlayGamesSettingsStash`).
- The chips of a capture flip at the second of its two strikes instead of after it.
- One platform sign-in per run, shared by achievements and the cloud save (`PlatformSignIn`); `CalmMomentWatcher` is shared by the config refresh and the cloud save.
- In a desktop window an online match reloads only after 10 s away.
- The Leaderboard button shows only while Google Play / Game Center can open its board.

### Removed
- `OrbitalLaserCaptureFx` and the procedural effects of the skills.

### Fixed
- Tank liquid kept the size from before the layout pass, and its bubbles covered only a part of a wide tank.

## [1.3.2] - 2026-12-26

### Added
- A newer config is applied without a restart: after a return to the app it waits until no match, online lobby or room, tutorial or intro runs, then loads behind the loading screen; a rules mismatch at sign-in refreshes once and retries once.
- AI ability limits per match (`maxCastsPerMatch`): casts are counted per AI side and cleared at every match start.
- Telemetry batches carry the protocol version, the config revision and its source.
- `attax_game_config_validate`: checks AttaxShared's `game-config` with the game's validator and writes `validated.json`.
- The config check replays the scripted first match and rejects rules that break it.
- Test runs and the playtest driver do not ask the server for a config; the server build watch includes `game-config`.
- Unity build workflows compare the exported game config with the live one before the build (`ci/check_game_config.sh`): a release build fails on a difference unless `allow_config_difference` is set, other builds warn.

### Changed
- Pointed the default production server URL (`online-config.json` and `OnlineConfig.serverBaseUrl`) to `https://www.evial.dev` (dropping `:5080`).
- Online timings moved from `online-config.json` to the exported `online-timings.json`; `online-config.json` keeps the server address and protocol client version.
- The version label names the protocol: `v<version> · P4 · <sha> · <time>`; the Editor reads the version from `VERSION`.
- Campaign screens read the levels from `CampaignService` instead of keeping a copy; a hint cap below the current pool no longer takes hints away on a win.

## [1.3.1] - 2026-12-26

### Changed
- The Progress popup has one Achievements and one Leaderboard button: each opens Google Play / Game Center when the platform is signed in, online and has the ids (achievements, board), and the built-in page otherwise; the "Platform awards" and "Platform ranking" buttons are gone.
- The Campaign project sheet uses the shared `ModalWindow` transition: it slides, fades and plays the popup sounds when it opens and closes.
- Classic menu chips: two layers instead of three, and only the near one collides (`MenuLayerConfig.collides`).
- ASTC (Android, iOS) and BC7 (WebGL) overrides for 99 sprites, chips, skill icons, targets, ice and portrait capped at 256 px: 43.2 MB of RGBA32 is now 4.4 MB on Android and 7.4 MB on a BC7 GPU; Android bundles `ataxx` 7.9 -> 0.74 MB, `achievementicons` 6.5 -> 0.95, `boardpreviews` 2.3 -> 0.14.
- The 30 match tracks moved from the `Sound` group to `GameplayMusic`, one bundle each (`sound` 31.7 -> 0.97 MB on Android); a WebGL override (AAC 0.2) brings them from 66.2 to 49.9 MB.
- The Campaign music loop is 83 s instead of 19 s and joins on a full phrase.

### Fixed
- The built-in achievement toast shows only when the platform does not announce the unlock itself (`IPlayerProgression.PlatformAnnounces`).
- Forced store update: a check that got no answer within the 3 s loading limit is repeated behind the menu with a 30 s limit, and again on any return to the app; an available update also blocks when Google Play refuses its own update screen (UPDATE opens the store page); Google Play's answer or refusal is logged.
- Classic menu chips: opposite-colour contacts bounced without a capture because of a per-layer strike limit and cooldown; both are removed.

## [1.3] - 2026-12-25

### Added
- Built-in Achievements and Leaderboard pages in the Progress popup (`attax_build_progress_screens`), 39 achievement icons in the `AchievementIcons` Addressables group (`attax_achievement_icons`).
- Board selection shows the project name of the selected board under the title, in the current language and text mode (`BoardSelectModalDataModel.boardName`).
- Toast for an achievement unlocked on this device, held until the match ends or is left (`PlayerProgressLogic.AnnounceUnlocks`, `ui.toast.achievement`); records merged from the server show none.
- One progress entry point `IPlayerProgression` with pluggable providers (Attax server, Google Play / Game Center): coalesced retrying sync, union merge, per-guest acknowledgment, cached board, native account owner marker.
- Client for protocol 3: platform-name, progress and clean-wins leaderboard routes (native and WebGL), `OnlineSession.EnsureAuthenticatedAsync` for REST without a hub.
- `Sync-Achievements.ps1` writes the server's achievement key allowlist.
- Classic mode product themes: per-product board cell sheets and falling icons in every match mode (`SpriteRainFx`, `ProductThemes` Addressables group, on demand), the same icons on the result banner, product emblems on the Campaign Map and Repo sheet, five saved icons per project (`attax.campaign.projectThemeIconIds`), and an own icon for each of the 30 projects on the Map (`ProjectIcons` Addressables group, `Tools/generate_project_icons.py`). The Help board diagram follows the board art. Engineer mode is unchanged.
- Story intro video (`Assets/StreamingAssets/video/story-intro.mp4`, `StoryIntro` unit) plays once before the first Campaign entry, with SKIP and a fallback when it cannot play.
- Desktop responsive UI layout comparison lab (`DesignMockups/DesktopLayouts/index.html`) with 5 widescreen gameplay approaches (A–E), desktop Start Menu, Campaign, Popups, and aspect-ratio viewport presets.
- Landscape screen polish: the portrait start menu and terminal styles stay as they are, centred by `LayoutMaxWidthFitter` caps; a board list up to 1036 units wide; Tech Tree cards scaled up to 2x, as wide as the Map (`CampaignGridMath.TechScale` limit); skill details popup at 1.5x; `background-screen-landscape.png` (`Tools/generate_landscape_background.py`), Classic chip and code-rain limits scaled by area or width, rain pool top-up, parallax `referenceTileWidth` with mirrored circuit textures, and a WebGL template that widens for desktop and tablet browsers (`ResponsiveLayoutSceneBuilder.Menu.cs`).
- Landscape gameplay layout (F · Deck R) for tablets, desktop and wide browser windows, picked once at launch (`ResponsiveLayoutService`, `ResponsiveLayoutRules`, load step 92 `loading.layout`); phones stay portrait and tablets landscape. `GameplayLayoutBinder`, a vertical bug rack, a square board map, an inline skills deck with keys 1-9 (`LandscapeSkillsCard`/`LandscapeSkillRow` prefabs) that shows the match's start state before the board reveal (`AtaxxActionExecutorService.PreviewSkillsDeck`), `attax_build_responsive_layouts`, `attax_layout_mode` (the Editor stays portrait without it), and a saved developer settings checkbox that forces landscape at the next launch (`DevSettingsDataModel.landscapeLayout`, ignored in release builds). `ProjectSettings` allows auto rotation and both landscapes.
- WebGL GitHub Pages deployment target (`deploy_pages` / `-DeployPages`) publishing decompressed builds to `alexxtaurus83/alexxtaurus83.github.io` (`/merge-conflict/` on `gh-pages`) via SSH deploy key.

### Changed
- Public names are server-generated or the platform account name; the client sends no typed name. Protocol version 3: a server older than this is reported as out of date and progress stays on the device.
- An expired guest is replaced only when the player opens the online lobby or the leaderboard.
- Android packages AndroidX Fragment 1.9.2 instead of the 1.0.0 / 1.1.0 that Google Play Games asks for (`PlayGamesDependencies.xml`, resolved by EDM).
- The ByteCode liquid fills the whole tank at any width; its full mark was fixed at the portrait width (`_FillEndInset` in `ByteCodeLiquid.shader`, `attax_liquid_preview --width`).
- Score bar sprites have no dark edge at the ends, which looked like a gap (`Tools/generate_bytecode_tanks.py`); Campaign Map project icons are 23 units instead of 27.

### Removed
- Name entry and rename in the online lobby and their texts.
- Home-server WebGL deployment target (`deploy_server` / `-DeployServer`), `ci/remote/*`, `ci/webgl-control.ps1`, and `ci/WebGlServer.Common.ps1`; WebGL now deploys to itch.io and GitHub Pages only.

## [1.2] - 2026-12-23

### Added
- Opponent move preview in offline matches: tapping a chip of the side not to move marks its clone and jump targets with still markers in that side's colour; no action is submitted.
- A tap on a dimmed skill shows the reason in a toast (not enough ByteCode, one skill per turn, nothing to use it on).
- Energy icon instead of the Classic balance text (`glyph-energy.png`, TMP sprite asset `EnergyIcon`, `Tools/generate_energy_glyph.py`).
- Audit ability (Classic name Burn; `AbilityKind` 10, `ActionKind` 9; three free levels that burn the opponent's ByteCode) in the shared engine and the game: its level button casts at once without targeting, `ability_audit` icon, AI tactician and gate (`auditDenialWeight`, `auditMinGainChips`, `auditSavingWindowCredits`, `auditKeepSurplusChips`): the AI burns only to stop a strong skill at its highest level that is worth casting on the board, and saves for its own costly skills first, `ActionError.OpponentHasNoCredits`.
- Block III in the game: targets enemy chips and empty cells with a marker per square, its own targeting line.
- Audit feedback: an `AuditDrain` timeline beat for every caster (one cue, `Sound.AuditDrain` = `CaptureZap` at low pitch; one `Warning` haptic; move log line with the real loss), a flash and a `-N` label on the victim's ByteCode tank (`ByteCodeDebitView`, scene layer `Board/ByteCodeDebit`), and the loss in the AI/remote callout title. Restart, surrender and screen exit clear it.
- Simulator tooling (not part of the game): `economy-sim --allow-red` / `--allow-blue` ability level limits, economy log schema 2 (cast order, Audit burn and opponent balance), `economy_metrics.py`, Audit lines in `analyze_ability_trace.py`.
- Campaign of 30 projects in 8 products: Phone and Weekend (projects 21-30), ten boards `story-21`..`story-30` (generator stream `Seed + 2`, boards 01-20 unchanged), their previews and Classic names (everyday things the AI can run; project 20 is Power Plant); XP growth 1.04 and budget slack 0.58.
- Research tree of 21 nodes in 3 columns (Block III and Audit I-III added, Wall removed; `MaxTechColumns` 3) with the new unlock schedule; achievements Gold Master 30 and Full Stack 21.
- SKILLS bar: nine ability icons in the Skills list order instead of the ByteCode number (silhouette = unresearched, blue-gray = no level affordable, full colour = affordable), one dash per researched level for two or three levels (cyan affordable, muted not) and an up chevron; with one human (AI, online, guided match) it always shows that side.
- Skill details popup `TechTreePopup` for two entry points: a Tech card body (that level) and a Skills tile body in a match (all levels, rows above the allowance locked); fixed header, scrolling body, lock reason line.

### Changed

- AI plays less predictably: on 10 % of its turns it casts a random useful skill instead of the strongest one or saving (`randomCastChance`, `randomCastMinGainChips`); each match seeds the AI's skill rolls.
- Tech Tree scrolls vertically (`ScrollRect` + `RectMask2D` under `Body/TechTree/Viewport`): 96x128 cards, one scale from the width only, opens at the bottom, a cipher reveal waits until the whole card is in view, the tutorial holds the tree at the bottom.
- Larger touch areas for the skill level chips and the tree cards (`raycastPadding`).
- A Story win lists only the skills that can be learned right now; the level sheet says what it opens the way to.
- Tutorial: Human and AI names, player result text, the caption keeps clear of the targeting bar, new energy line.
- Test runner: one batch for several EditMode fixtures, `-Recompile`, `-RerunFailed`, analyzer beside the tests; `-Fast` skips unchanged package tests and `SlowSearch`; affected-test map names methods instead of whole scenario fixtures.
- The hidden Campaign screen no longer rebuilds its cards during matches; it rebuilds once when opened.
- Shared bases for localized popups (`LocalizedModalLogic`) and SignalR transports (`HubTransportBase`); failures of best-effort cleanup steps and platform identity reads are now logged (`SafeCleanup`, `PlatformIdentity`).
- `HapticFeedbackHub` keeps only the button tap; `MenuBackgroundLogic` reads its state from the models instead of copies.
- `GameObjectPoolService` has one pool implementation for Addressable and prefab keys; prefab `PreCreate` now counts checked-out instances too.
- A hinted chip gets a green glow behind it instead of the tone pulse on the portrait; the guided tutorial marks the exact destination of an area move.
- Larger text in the match HUD; the dialogue Skip button is larger and always at the bottom left; the last dialogue line says Next.
- The Campaign skills tab is labelled Learn; the first tutorial speaker is the bug checking team; surrender results say who gave up.
- Board choice has a cut-corner selection frame; the chosen room colour has a glow of the button's shape (`glow-chamfer-white`); new room colour label; the effect strength shows its value on the right; Settings toggles without the extra frame.
- The board outline no longer turns red with the music.
- Move log: shorter commit and rollback lines, so they fit the log width.
- Exported shared build: Block III also closes an empty cell; rules schema 3 (`auditBurnBonusPercent`), AI config schema 2, protocol 2; Wall removed and its enum values (`AbilityKind` 4, `ActionKind` 3) retired. Online play needs a server on protocol 2.
- Campaign save version 2: a version-1 save starts the campaign over once; names, onboarding, settings and achievements stay.
- `AbilityTextService` caches names per language and text mode and formats targeting lines per level and Audit amounts from the shared burn rule.
- Ability balance checked on the 20 Campaign boards and kept: Audit 40/50/60 with burn bonus 0/30/50 %, Block III 60.
- Saved Campaign name lists keep their order when the campaign grows and only the new slots are drawn (`CampaignService.AssignNames`); broken or oversized lists are still redrawn.
- Skills list: every tile has level buttons (single-level skills `I`, at most 45 wide) and only they use a skill; the tile body only reads. Tech cards keep research on the research button, whose enlarged touch area no longer covers the card body (top padding -62 to -10).
- Popup classes, views, keys (`story.tech.kind/tiers/price_note`) and event (`TechTreePopupOpenedEvent`) carry the Tech Tree popup name; stat key `wikiOpened` and achievement IDs unchanged, the achievement now says "skill description".
- The distinct-skills achievement stat no longer counts the retired Wall bit.
- Help, Skills page: level buttons, reading a card, the opponent's drain, and skills that need no cell.
- The SKILLS title no longer changes while a skill is armed; the tutorial caption of the bar explains the bright icon instead of the number.
- Campaign backdrop: one shared `UiParallaxBackdrop` follows the scroll of the open tab (`Follow`), so Learn has the parallax too.
- Campaign Map: product title bars at alpha 0.92, a near-transparent fill (alpha 0.25) behind the projects.
- Skills list: the balance next to the close button is gone (the tank shows it); SKILLS bar icons are 6 units apart.

### Fixed
- The targeting bar title was behind the camera (local Z), so name, price and effect were invisible; its two text lines and the Cancel button are now aligned.
- Move log: every line follows the chip lead colour again (combo and skill lines had a fixed side colour), and a lead of a few chips is already visible.
- A loss against the AI shows the defeat title.
- Skill tree prices are localized; double space in the welcome line.
- A private room that is still closing no longer wipes the next hosted room.
- A repeated surrender sends one online resign request while the first is in flight.
- The online domination haptic plays only when the opponent has no chips left.
- Telemetry keeps the focus state of an app that starts in the background.
- Closing the app in the background keeps the scheduled research notification.
- The Hint button no longer stays disabled after the skill list was opened and closed.
- Tests: `OnlineMatchControllerTests` and one `RegressionIncidentTests` case run in `PrefsSandbox` and no longer add online losses to the developer's save; outdated scenario assertions updated.

### Removed
- The Wall skill: tile, research node, texts, `ability_wall` address, `wall.png` and its drawing code in `Tools/generate_ability_icons.py`.
- The Campaign Guide page (`Campaign/Wiki`, `CampaignWikiCard.prefab`, its tab, filters, strings, `ui.wikiColumns`, `playedWikiReveals`; an older v1 save still loads).
- Dead code, `SfxCue`, interfaces without users (`IDialogueWriter`, `INavigatorBackHandler`, `ITutorialService`), `LoadPipeline.RunSync`, `commitOnly`, Map reveal keys, unused `using` lines.
- The afford pulse of the SKILLS tab (`UiAnimations.PlayAffordPulseLoop`, its tween values) and the `READY: <NAME>` title (`abilities.tab.armed`).
- Learned / Not learned status chip and the per-level check/lock icons of the skill popup; the separate tile price label of single-level skills.

## [1.1] - 2026-12-23

### Added
- Offline exit dialog with three choices: continue, start again (no loss, no result), give up.
- REPLAY after a Story win with 1 or 2 stars; play icon button on finished map levels.
- Rename in the online lobby (`OnlineSession.RenameAsync`); hidden when a platform name exists.
- 11 Classic announcer phrases, EN and RU, with 22 voice clips. Engineer keeps its own set (`.eng` rows).
- Combo and skill lines in the move log.
- Lobby scan band on refresh; Retro pulse on the hinted target marker.
- Player release notes are sent to Google Play by the Android workflow.
- Forced store update on Android and iOS (`Base/AppUpdate`, `app-update:2.1.0`): a newer store version blocks play on the loading screen; a failed check lets the player in. Editor command `attax_app_update_fake`.

### Changed
- Tutorial: 23 steps, one capture step, clearer hint text, caption changes on the accepted tap, card keeps clear of the XP header.
- Difficulty buttons are one family with 1 to 3 bugs and pixel damage.
- Map stages are chamfered panels with a filled title bar.
- Star conditions on the project sheet use star icons.
- Bug tray scanner is slower (2 s pass every 5 s) and shakes the bugs it touches.
- Move markers have no colour animation; clone markers are still.
- Texts: HUD label «ПРОВЕРЕНО» (Classic RU); Engineer RU 8-chip combo «ПОЛНАЯ ПЕРЕЗАПИСЬ», new clip.

### Fixed
- Blue and Red clocks always add up to the match time.
- Endless tween loops left by the bug tray after a restart from a tween callback.
- Text mode popup: the selection frame has the card's cut corners.

## [1.0] - 2026-12-23

- First release for closed testing on Google Play (build 94).
