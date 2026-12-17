Toolchain is done. Resume the original task, inspection only, no mod code yet.

1. Save the full hook list into the repo:
   cd reach_hitbox_indicator
      mkdir -p notes
         cargo horizon-mod hooks all --all > notes/hooks-all.txt

         2. Search notes/hooks-all.txt AND the SDK source under .horizon/sdk/api/crates
            (case-insensitive) for each of these, and show the matching lines with file paths:
               - world/level render hooks: render_world, render_level, render_entities, after_entities, render_last, debug
                  - 3D drawing: line, lines, box, outline, wireframe, aabb, shape, cuboid
                     - entities: entity, players, nearby, iter_entities, get_entity
                        - bounding box: bounding_box, bbox, aabb, hitbox, min, max
                           - targeting: hit_result, crosshair, pick, raycast, ray_trace, target, reach, attack, interaction_range
                              - local player and camera: local_player, camera, eye, look, position
                                 - player check: is_player, entity_type, kind
                                    - settings: config, setting, option, toggle, keybind

                                    3. Then answer this checklist, each as PRESENT (exact name, full signature, file)
                                       or MISSING:
                                          [ ] world-space render hook
                                             [ ] draw a 3D box outline / lines in world coordinates
                                                [ ] list or read other players without scanning all entities every frame
                                                   [ ] entity bounding box getter
                                                      [ ] local player eye position + look direction
                                                         [ ] Horizon's own crosshair/attack target result, its reach distance, line of sight
                                                            [ ] check an entity is a player and exclude the local player
                                                               [ ] per-mod settings (toggle, number, color)

                                                               If anything required is MISSING, stop and list exactly what is missing.
                                                               If everything is PRESENT, tell me and wait for my go-ahead before writing code.