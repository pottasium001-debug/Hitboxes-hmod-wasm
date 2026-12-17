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
