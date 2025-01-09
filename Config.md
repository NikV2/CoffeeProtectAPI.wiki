```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                         CoffeeProtect                                        |
# |                                                                                              |
# |                               Discord: https://discord.gg/m7j2Y9H                            |
# |                                                                                              |
# |                                           Author: Nik                                        |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+
# The server name that will be shown in Player Logs
server_name: Server

# Should we enable alerts for admins when they join?
toggle_alerts_on_join: true

# How often should we clear invalid player cache? (In minutes)
cache_interval: 10

# Should we also send alerts in console?
alert_console: true

# Discord Settings
discord:

  # Would you like to Sync CoffeeProtect Alerts to your Discord Server?
  enabled: false

  # The webhook message name
  webhook_name: CoffeeProtect

  # The webhook icon url
  webhook_icon_url: https://raw.githubusercontent.com/NikV2/CoffeeProtectAPI/main/img/ICON.png

  # The Channel Webhook URL
  # This is the URL that the webhooks will be sent to
  webhook_url: ''

# Log Settings
logs:

  # Should we enable logging?
  enabled: true

  # What type of Database should we use for logging?
  # Supported types: YAML, MYSQL, SQLITE
  type: YAML

  # Logs older than this value of Days will be cleared
  clear_days: 5

  # MySQL Settings (Requires MySQL Type)
  mysql:
    host: localhost
    port: 3306
    database: database
    user: root
    password: ''
    use_ssl: false

# Client Settings
client_settings:

  # Should we alert the staff members when a player joins with a non vanilla client?
  alert_non_vanilla: true

  # Client Brands that contain the following, Will be prevented from joining the server
  # NOTE: At least one value has to exist, If you want to disable this simply put something random
  banned_clients:
  - cmclient

# General Settings
settings:

  # Should we validate certain actions and conditions in order to prevent exploits?
  # This will validate actions such as inventory actions while teleporting
  action_validator:

    # Should we enable this?
    enabled: true

    # Should we eject players with invalid vehicle status?
    invalid_vehicle: true

    # Should we kick for invalid player status?
    invalid_player_status: true

    # The maximum projectile velocity allowed
    maximum_projectile_velocity: 15.0

    # The delay between shear usages (In milliseconds)
    shear_delay: 500

    # The delay between container opening (In milliseconds)
    container_open_delay: 100

    # Should we close player inventories when they break blocks?
    close_inventory_on_block_break: true

    # Should we close player inventories when they teleport?
    close_inventory_on_teleport: true

    # Should we close player inventories when they quit?
    close_inventory_on_quit: true

    # Should we close inventories from entities inside unloaded chunks?
    close_inventory_on_chunk_unload: true

    # Should we close player vehicle inventories when they quit?
    close_vehicle_inventory_on_quit: true

  # Should certain commands be disabled?
  # This can help prevent exploits due to certain plugin issues
  disable_commands:

    # Should we enable this?
    enabled: true

    # All commands sent in a delay smaller than this amount will be cancelled (In milliseconds)
    # NOTE: This is for all commands, not just disabled ones
    cooldown: 200

    # What should we replace the disabled command with?
    replace: /help

    # Commands listed below will be blocked
    commands:
    - /$
    - /skill
    - /mv ^
    - /mv help <
    - /mvhelp <
    - /multiverse-core:mv ^
    - /to
    - //to
    - /fastasyncworldedit:to
    - //calc
    - //calculate
    - //eval
    - //evaluate
    - //solve
    - //asc
    - //ascend
    - //desc
    - //descend
    - /execute
    - /hd readtext
    - /holo readtext
    - /hologram readtext
    - /holograms readtext
    - /holographicdisplays readtext

  # Should invalid teleports be cancelled?
  # This fixes certain teleport exploits that can lead to server crashes
  disable_invalid_teleports:

    # Should we enable this?
    enabled: true

    # The delay between portal teleportations (In milliseconds)
    portal_delay: 1000

    # The delay between validating and processing portal teleportations (In ticks)
    validation_delay: 15

  # Should we prevent certain exploits with redstone?
  redstone:

    # Should we enable this?
    enabled: true

    # Should we check for a certain trapdoor redstone crash method?
    trapdoor_fix: true

    # Should we check for certain piston exploits that allow duplication glitches to occur?
    # NOTE: This is not needed if your server is up to date, especially if you're using Paper they will most likely be fixed
    # However this will act as an additional layer of protection
    piston_fix: true

    # Should we check for a certain dispenser crash method?
    dispenser_fix: true

  # Should we check for large amounts of entities within chunks?
  # NOTE: This will only check for non living entities such as Snowballs, Boats e.t.c
  # This can help prevent crashes due to players abusing throable entities or vehicles
  entity_limit:

    # Should we enable this?
    # NOTE: This is not supported on Folia
    enabled: true

    # Should we use an asynchronous task to check for entities in loaded chunks?
    # Enable this if you need additional protection
    task: false

    # How often should the task run? (In seconds)
    task_interval: 30

    # The maximum amount of non living entities allowed in a chunk
    maximum_amount: 100

  # Should certain packets be blacklisted?
  disable_packets:

    # Should we enable this?
    enabled: false

    # Packets listed below will be cancelled
    # NOTE: It is highly recommended to keep the AUTO_RECIPE packet disabled since there's many exploits with it on the latest versions of minecraft
    # Make sure the packets listed are in capitals
    packets:
    - AUTO_RECIPE

  # Should map tracking be cancelled?
  disable_map_tracking:

    # Should we enable this?
    enabled: true

  # Should invalid block placements be cancelled?
  # This fixes a block placing exploit found in the newer versions of Minecraft that allows players to build in the air
  disable_invalid_placements:

    # Should we enable this?
    enabled: true

  # Should disconnecting force the player to eject?
  # This fixes a rare issue that occurs with certain Protocol plugins and can lead to exploits
  disable_vehicle_disconnect:

    # Should we enable this?
    enabled: true

  # Should login attempts with null addresses be cancelled?
  # This fixes certain login exploits
  disable_null_address:

    # Should we enable this?
    enabled: true

  # Should we cancel packets sent by offline players?
  disable_offline_packets:

    # Should we enable this?
    enabled: true

# Punish Settings
punish:

  # The maximum violation amount in order to punish the player
  max_violations: 5

  # How often should we clear the player violations? (In minutes)
  violation_reset_interval: 5

  # The commands that will be executed once a player reaches the maximum violation amount
  # (%nl% for new line)
  punish_commands:
  - ban %player% Exploit Attempt

# Checks Settings
checks:

  # Invalid Item Check
  # This checks for invalid items
  # NOTE: If your server uses any type of custom items plugin that modify the vanilla values
  # You should disable this check or customize it to fit your server
  invalid_item:

    # Should we enable this check?
    enabled: true

    # The maximum NBT length (-1 to disable)
    max_nbt_length: 57500

    # The maximum display name length (-1 to disable)
    max_displayname_length: 256

    # The maximum lore size (-1 to disable)
    max_lore_size: 64

    # The maximum stack size (-1 to disable)
    max_stack_size: 64

    # The maximum durability (-1 to disable)
    max_durability: 32767

    # The maximum book title length (-1 to disable)
    max_book_title_length: 32

    # The maximum book author length (-1 to disable)
    max_book_author_length: 15

    # The maximum book page count (-1 to disable)
    max_book_page_count: 50

    # The maximum book page bytes (-1 to disable)
    max_book_page_bytes: 300

    # The maximum firework data (-1 to disable)
    max_firework_data: 12

    # The maximum firework colors (-1 to disable)
    max_firework_colors: 12

    # The maximum firework power (-1 to disable)
    max_firework_power: 3

    # The maximum potion effects (-1 to disable)
    max_potion_effects: 2

    # The maximum potion duration (-1 to disable)
    max_potion_duration: 9600

    # The maximum potion amplifier (-1 to disable)
    max_potion_amplifier: 2

    # The maximum enchantment level (-1 to disable)
    max_enchantment_level: 10

  # Invalid Custom Payload Check
  # This checks for invalid custom payload packets
  invalid_custom_payload:

    # Should we enable this check?
    enabled: true

  # Invalid Packet Check
  # This checks for invalid packet size
  invalid_packet:

    # Should we enable this check?
    enabled: true

    # Should we check for invalid doubles?
    double: true

    # Should we check for invalid floats?
    float: true

    # Should we check for invalid integers?
    integer: true

    # Should we check for invalid longs?
    long: true

    # Should we check for invalid bytes?
    byte: true

    # Should we check for invalid strings?
    string: true

    # The maximum string length allowed
    max_string_length: 2031

    # Should we check for invalid bytebufs?
    bytebuf: true
    min_bytebuf_capacity: 0
    min_bytebuf_refcnt: 1

    # CoffeeProtect automatically assigns the best default value depending on your server
    max_bytebuf_size: 6144

  # Invalid Chat Check
  # This checks for invalid chat messages
  invalid_chat:

    # Should we enable this check?
    enabled: true

    # The maximum chat input length allowed
    max_input_length: 256

  # Invalid Tab Complete Check
  # This checks for invalid tab complete packets
  invalid_tab_complete:

    # Should we enable this check?
    enabled: true

    # Should we prevent certain methods that can allow a player to get the plugin list?
    prevent_plugins_exploit: true

    # The maximum completion input length allowed
    max_input_length: 256

  # Invalid KeepAlive Check
  # This check for invalid keepalive packets that may lead to exploits
  invalid_keepalive:

    # Should we enable this check?
    enabled: true

  # Invalid Window Click
  # This checks for invalid window click packets
  invalid_window_click:

    # Should we enable this check?
    enabled: true

    # Should we prevent lectern inventories?
    prevent_lectern_inventory: true

    # Should we prevent swap actions in plugin GUIs?
    prevent_swaps_in_gui: true

  # Invalid Settings
  # This checks for invalid settings packets
  invalid_settings:

    # Should we enable this check?
    enabled: true

  # Invalid Creative Slot
  # This checks for invalid creative slot packets
  invalid_creative_slot:

    # Should we enable this check?
    enabled: true

  # Invalid Sign
  # This checks for invalid sign packets
  invalid_sign:

    # Should we enable this check?
    enabled: true

    # The maximum sign text length allowed
    # CoffeeProtect automatically assigns the best default value depending on your server
    max_length: 125

  # Packet Decoder Check
  # This checks for invalid packet data
  packet_decoder:

    # Should we enable this check?
    enabled: true
    null_address: true
    min_bytebuf_capacity: 0
    min_bytebuf_refcnt: 1

    # CoffeeProtect automatically assigns the best default value depending on your server
    max_bytebuf_size: 6144

  # Invalid Position Check
  # This checks for invalid position packets
  invalid_position:

    # Should we enable this check?
    enabled: true

    # Should player movements inside unloaded chunks be prevented?
    # This will also prevent hopping between unloaded chunks
    # This works somewhat similarly to paper's built in config option
    # NOTE: If that paper option is enabled you should disable this
    prevent_chunk_overload: true
    max_xyz: 3.0E7
    max_yaw: 3.4028234E35
    max_pitch: 90.0

  # Packet Limiter Check
  # This checks if the player sends too many packets within a time period
  packet_limiter:

    # Should we enable this check?
    enabled: true

    # The maximum packet rate
    # Default is 220.0, which is around 800 packets per second depending on the packet rate settings
    # Feel free to increase or decrease this value depending on your settings and server environment
    max_packet_rate: 220.0

    # The reset time (In milliseconds) between rate resets
    # Default value is 1000 which is one second
    reset_time: 1000

    # Packet rate settings
    # The default values are the recommended ones, but feel free to add, remove or modify any values
    # NOTE: The default packet rate amount for packets not listed here is 1.0
    packet_rates:
      FLYING: 0.125
      POSITION: 0.125
      POSITION_LOOK: 0.125
      LOOK: 0.125
      SETTINGS: 0.05
      TRANSACTION: 0.05
      PONG: 0.05
      BLOCK_PLACE: 0.25
      USE_ITEM: 0.25
      ARM_ANIMATION: 0.25
      USE_ENTITY: 0.25
      STEER_VEHICLE: 0.125
      VEHICLE_MOVE: 0.125
      UPDATE_SIGN: 10.0
      AUTO_RECIPE: 7.5
      ABILITIES: 5.0
      ENTITY_ACTION: 2.0
      TAB_COMPLETE: 3.25
      CUSTOM_PAYLOAD: 2.25
      WINDOW_CLICK: 2.0
      CLIENT_COMMAND: 5.0
      BLOCK_DIG: 0.75
      CLIENT_TICK_END: 0.5

    # Should we time out the player instead of punishing?
    timeout: true

  # Invalid Block Placement Check
  # This checks for invalid block placement packets
  invalid_block_placement:

    # Should we enable this check?
    enabled: true

    # The maximum place distance allowed
    max_distance: 25

  # Invalid Spectate Check
  # This checks for invalid spectate packets
  invalid_spectate:

    # Should we enable this check?
    enabled: true

  # Invalid Abilities Check
  # This checks for invalid abilities packets
  invalid_abilities:

    # Should we enable this check?
    enabled: true

  # Self Damage Check
  # This checks if the player damages himself
  self_damage:

    # Should we enable this check?
    enabled: true

```