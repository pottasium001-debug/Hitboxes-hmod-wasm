World render hook

fn render_level_stage(&self, host: &dyn ClientHost, event: &mut RenderLevelStageEvent<'_>) — mod_api_generated.rs
hook:world_drawn — hooks-all.txt
3D world lines

pub struct WorldLine { pub from: [f64; 3], pub to: [f64; 3], ... } — world_draw.rs
impl WorldLine::new(...) — world_draw.rs
Player listing

fn client_tab_list(&self) -> Option<ClientTabList> — services.rs
fn level_online_players(&self, level: LevelRef) -> Option<Vec<PlayerRef>> — levels.rs
fn host.player(&self, uuid: u128) -> Option<PlayerRef> — players.rs
Entity bounding box

fn entity_bounding_box(&self, entity: EntityRef) -> Option<[[f64; 3]; 2]> — entities.rs
Local player eye and look direction

fn local_player(&self) -> Option<PlayerRef> — menus.rs
fn entity_eye_position(&self, entity: EntityRef) -> Option<[f64; 3]> — entities.rs
fn entity_view_vector(&self, entity: EntityRef) -> Option<[f64; 3]> — entities.rs
fn camera(&self) -> Option<Camera> — client_view.rs
Crosshair, reach, and line of sight

fn crosshair_target(&self) -> Option<CrosshairTarget> — client_view.rs
fn targeting(&self) -> ClientTargeting — client_view.rs
fn entity_pick(&self, entity: EntityRef, distance: f64) -> Option<ClipHit> — entities.rs
Player identification

fn entity_kind(&self, entity: EntityRef) -> Option<EntityTypeKey> — entities.rs
PlayerRef::entity(self) -> EntityRef — types.rs
Per-mod settings

SettingSpec::toggle(...), range(...), and color(...) — mod_settings.rs
setting_bool, setting_f64, and setting_color — config.rs

Source check for the requested API details

World drawing

hook:world_drawn — hooks-all.txt
    The world is drawn (NeoForge: RenderLevelStageEvent.AfterLevel); not called on the
    title-screen panorama. The generated API file does not declare WorldDrawn or the
    WorldDrawContext::lines method.

Player render hook

render_player_pre — mod_api_generated.rs
    Before a player is drawn (NeoForge's RenderPlayerEvent.Pre): once a frame for each other
    player in view and for this window's player in third person (including F5 front view)
    or when render_first_person_body opted in. It runs before render_living_pre. `player` is
    its render state, `who` its profile name and whether it is this window's own player, and
    `draw` the frame render_living_pre gets. Set `canceled` to skip all of the player's
    drawing this frame, `render_living_pre`, `render_living_post` and `render_player_post`
    included. Left uncanceled, `hidden.hide(part)` (or `hidden.hide_named(name)`) leaves only
    that part out of the vanilla model this frame (after Skin Customization), as a mod drawing
    its own outer skin layer does: a hidden part takes its children with it (the hat goes with
    the head), while its armour, held items and other layers keep every part. The name `cape`
    leaves the player's cape out this frame (vanilla's `AvatarRenderState.showCape`,
    `PlayerCapeModel`'s part), as a mod's armour over the back does. Side: client.
    Return `Flow::Cancel` to take it: this sets `canceled`, and later mods are skipped unless
    they listen with `#[listener(receive_cancelled)]`; those see `event.cancelled` and may
    set it back to `false`.

Entity box and local player

fn entity_bounding_box(&self, entity: EntityRef) -> Option<[[f64; 3]; 2]> — entities.rs
    Returns the entity box's lowest and highest corners. It may be unavailable for markers,
    End crystals and the dragon; on a client it reads a tracked entity's copy or the local
    player's predicted box.
    local_player is not declared in entities.rs.

Client targeting

crosshair_target — client_view.rs
    Reads the ordinary block-or-entity pick using the game's targeting ray, reach and
    occlusion; None without a client world or on a miss.
targeting — client_view.rs
    Reads current targeting controls; reach comes from the player's vanilla interaction-range
    attributes, including server and equipment modifiers.
set_targeting — client_view.rs
    Sets controls for subsequent picks. Attack checks are still applied, and this does not
    change server reach checks or attack cooldowns.

Setting constructors

SettingSpec::toggle(key: impl Into<String>, label: impl Into<String>, default: bool) — mod_settings.rs
SettingSpec::range(key: impl Into<String>, label: impl Into<String>, min: f64, max: f64, step: f64, default: f64) — mod_settings.rs
SettingSpec::color(key: impl Into<String>, label: impl Into<String>, default: u32) — mod_settings.rs

Stop conditions

- The requested generated file does not contain the WorldDrawn, WorldDrawContext::lines,
  EntityRef type definition, or PlayerRef::within_entity_reach declarations/details.
- hooks-all.txt has only a truncated render_player_pre summary; the full description above
  comes from mod_api_generated.rs.
- entities.rs does not declare local_player.
- mod_settings.rs defines SettingSpec constructors, but not the exact
  Registrar::register_setting signature.

Plain-text API excerpts and stop conditions — api-source-reference.txt
