# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`define `[`VERSION`](#config_8h_1a1c6d5de492ac61ad29aec7aa9a436bbf)            | 
`define `[`VERSION_MAJOR`](#config_8h_1a1a53b724b6de666faa8a9e0d06d1055f)            | 
`define `[`VERSION_MINOR`](#config_8h_1ae0cb52afb79b185b1bf82c7e235f682b)            | 
`define `[`VERSION_PATCH`](#config_8h_1a901edadf17488bb6be1ac9a1e3cfea7a)            | 
`define `[`VERSION_SUFFIX`](#config_8h_1a20831b0e0f04f661b85338bd663b792e)            | 
`define `[`DISCORDBOT_EXPORT`](#config_8h_1a836091fb8a37669a4e9538b69f82e0f4)            | 
`define `[`DISCORDBOT_UNIX`](#config_8h_1acb20955e5e59b1a43e9040de6f586f3f)            | 
`namespace `[`DiscordBot`](#namespace_discord_bot) | 
`struct `[`DiscordBot::CFactory::gen`](#struct_discord_bot_1_1_c_factory_1_1gen) | 
`struct `[`DiscordBot::CFactory::gen< 0, S... >`](#struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4) | 
`struct `[`DiscordBot::atomic::locked_ref`](#struct_discord_bot_1_1atomic_1_1locked__ref) | 
`struct `[`DiscordBot::CFactory::seq`](#struct_discord_bot_1_1_c_factory_1_1seq) | 

## Members

#### `define `[`VERSION`](#config_8h_1a1c6d5de492ac61ad29aec7aa9a436bbf) 

#### `define `[`VERSION_MAJOR`](#config_8h_1a1a53b724b6de666faa8a9e0d06d1055f) 

#### `define `[`VERSION_MINOR`](#config_8h_1ae0cb52afb79b185b1bf82c7e235f682b) 

#### `define `[`VERSION_PATCH`](#config_8h_1a901edadf17488bb6be1ac9a1e3cfea7a) 

#### `define `[`VERSION_SUFFIX`](#config_8h_1a20831b0e0f04f661b85338bd663b792e) 

#### `define `[`DISCORDBOT_EXPORT`](#config_8h_1a836091fb8a37669a4e9538b69f82e0f4) 

#### `define `[`DISCORDBOT_UNIX`](#config_8h_1acb20955e5e59b1a43e9040de6f586f3f) 

# namespace `DiscordBot` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`AccessMode`](#_i_controller_8hpp_1a8e603eac4deec7f646df195f5272703c)            | Access modes for commands.
`enum `[`Intent`](#_i_discord_client_8hpp_1a8ca3f125bd51825b5417e97b03d9fe0b)            | 
`enum `[`ActionType`](#_action_8hpp_1af8dc58963c47b418fa215609369cc359)            | 
`enum `[`ActivityType`](#_activity_8hpp_1afea4e24fffced8580cf8fc590c78b6f9)            | 
`enum `[`ActivityFlags`](#_activity_8hpp_1adeb02e7495adc02a35a92125359684a2)            | 
`enum `[`ChannelTypes`](#_channel_8hpp_1a5612e2bc368a68a1148fca8ca3626dab)            | 
`enum `[`DiscordClientErrorType`](#_discord_exception_8hpp_1aa67b29632eaf4c77805e72df72e20984)            | 
`enum `[`MentionTypes`](#_message_8hpp_1a9c086f16d969841310fc96c9d8d332e8)            | 
`enum `[`OnlineState`](#_online_state_8hpp_1a9516131127215088437b9032d8cfc808)            | Online state of the bot.
`enum `[`Permission`](#_role_8hpp_1a2a6920ddf042babc0b2bd58c27497836)            | Permission bits for different roles. For more info see [here](https://discord.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags).
`enum `[`UserFlags`](#_user_8hpp_1a8733362fa0116c52af53b3bed9d27cb7)            | 
`enum `[`PremiumTypes`](#_user_8hpp_1a87f15d92880eed83d467a131ee2e09c6)            | 
`public DISCORDBOT_EXPORT std::string `[`AccessModeToString`](#_i_controller_8hpp_1a2aad6e8baf284e7d851df1043b7fb3a8)`(AccessMode Mode)`            | 
`public inline Intent `[`operator\|`](#_i_discord_client_8hpp_1a694e838599e3ec1962b81f6823459540)`(Intent lhs,Intent rhs)`            | 
`public inline ActionType `[`operator\|`](#_action_8hpp_1a46be810c8ef024bf6f55b1e0bb0d52e0)`(ActionType lhs,ActionType rhs)`            | 
`public inline ActionType `[`operator&`](#_action_8hpp_1ae3899d8542986fa730eb1cc827433622)`(ActionType lhs,ActionType rhs)`            | 
`public inline ActivityFlags `[`operator\|`](#_activity_8hpp_1ae682e579e94012b6a65acadef1386af3)`(ActivityFlags lhs,ActivityFlags rhs)`            | 
`public template<>`  <br/>`inline rT `[`operator+`](#atomic_8hpp_1aa2e0cea3bc3a6761f9a3a313dc61ae04)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)`            | 
`public template<>`  <br/>`inline rT `[`operator-`](#atomic_8hpp_1aeac9a6ac057656957009cc1fa4d775d0)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)`            | 
`public template<>`  <br/>`inline rT `[`operator*`](#atomic_8hpp_1aa5199490dda59fbd6f4255daebc764cf)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)`            | 
`public template<>`  <br/>`inline rT `[`operator/`](#atomic_8hpp_1ad9384c0fad170a4854489b1dd4c071be)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)`            | 
`public template<>`  <br/>`inline bool `[`operator==`](#atomic_8hpp_1a50d50529f9cccba00e614318a17decf1)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)`            | 
`public template<>`  <br/>`inline std::ostream & `[`operator<<`](#atomic_8hpp_1a1621fb09e7f28c59bb5942acbd1ac66e)`(std::ostream & of,const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)`            | 
`public template<>`  <br/>`inline std::istream & `[`operator>>`](#atomic_8hpp_1a113a17affc0bc066517b3f2a9c251216)`(std::istream & in,`[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)`            | 
`public inline Permission `[`operator\|`](#_role_8hpp_1a6f4b5b69e2b5ef40850362e97b873196)`(Permission lhs,Permission rhs)`            | 
`public inline Permission `[`operator&`](#_role_8hpp_1a27c2bcc0e4b1411321261f35931ce2e8)`(Permission lhs,Permission rhs)`            | 
`class `[`DiscordBot::atomic`](#class_discord_bot_1_1atomic) | 
`class `[`DiscordBot::CAction`](#class_discord_bot_1_1_c_action) | 
`class `[`DiscordBot::CActivity`](#class_discord_bot_1_1_c_activity) | 
`class `[`DiscordBot::CChannel`](#class_discord_bot_1_1_c_channel) | 
`class `[`DiscordBot::CCommandContext`](#class_discord_bot_1_1_c_command_context) | Contains all informations about a command which was sended.
`class `[`DiscordBot::CDiscordClientException`](#class_discord_bot_1_1_c_discord_client_exception) | 
`class `[`DiscordBot::CEmbed`](#class_discord_bot_1_1_c_embed) | 
`class `[`DiscordBot::CFactory`](#class_discord_bot_1_1_c_factory) | 
`class `[`DiscordBot::CGuild`](#class_discord_bot_1_1_c_guild) | 
`class `[`DiscordBot::CGuildMember`](#class_discord_bot_1_1_c_guild_member) | 
`class `[`DiscordBot::CMessage`](#class_discord_bot_1_1_c_message) | 
`class `[`DiscordBot::CModifyChannel`](#class_discord_bot_1_1_c_modify_channel) | 
`class `[`DiscordBot::CModifyMember`](#class_discord_bot_1_1_c_modify_member) | 
`class `[`DiscordBot::CParty`](#class_discord_bot_1_1_c_party) | 
`class `[`DiscordBot::CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites) | 
`class `[`DiscordBot::CRole`](#class_discord_bot_1_1_c_role) | 
`class `[`DiscordBot::CSecrets`](#class_discord_bot_1_1_c_secrets) | 
`class `[`DiscordBot::CSongInfo`](#class_discord_bot_1_1_c_song_info) | 
`class `[`DiscordBot::CUser`](#class_discord_bot_1_1_c_user) | 
`class `[`DiscordBot::CVoiceState`](#class_discord_bot_1_1_c_voice_state) | 
`class `[`DiscordBot::IAction`](#class_discord_bot_1_1_i_action) | 
`class `[`DiscordBot::IAudioSource`](#class_discord_bot_1_1_i_audio_source) | Interface for voice connections.
`class `[`DiscordBot::ICommand`](#class_discord_bot_1_1_i_command) | Interface to handle commands.
`class `[`DiscordBot::ICommandsConfig`](#class_discord_bot_1_1_i_commands_config) | 
`class `[`DiscordBot::IController`](#class_discord_bot_1_1_i_controller) | Controller interface which receives events from the client.
`class `[`DiscordBot::IDiscordClient`](#class_discord_bot_1_1_i_discord_client) | 
`class `[`DiscordBot::IFactory`](#class_discord_bot_1_1_i_factory) | 
`class `[`DiscordBot::IGuildAdmin`](#class_discord_bot_1_1_i_guild_admin) | This interface covers all function where you need special rights on a server.
`class `[`DiscordBot::IMusicQueue`](#class_discord_bot_1_1_i_music_queue) | Thread safe music queue interface.
`struct `[`DiscordBot::SCommandDescription`](#struct_discord_bot_1_1_s_command_description) | Describes the command.
`struct `[`DiscordBot::SMention`](#struct_discord_bot_1_1_s_mention) | 

## Members

#### `enum `[`AccessMode`](#_i_controller_8hpp_1a8e603eac4deec7f646df195f5272703c) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
OWNER            | This command can only be accessed by the owner.
ROLE            | This command can only be accessed by a given role.
EVERYBODY            | Free for all.

Access modes for commands.

#### `enum `[`Intent`](#_i_discord_client_8hpp_1a8ca3f125bd51825b5417e97b03d9fe0b) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
GUILDS            | 
GUILD_MEMBERS            | Please visit [this](https://discord.com/developers/docs/topics/gateway#privileged-intents) website to use this intent.
GUILD_BANS            | 
GUILD_EMOJIS            | 
GUILD_INTEGRATIONS            | 
GUILD_WEBHOOKS            | 
GUILD_INVITES            | 
GUILD_VOICE_STATES            | 
GUILD_PRESENCES            | Please visit [this](https://discord.com/developers/docs/topics/gateway#privileged-intents) website to use this intent.
GUILD_MESSAGES            | 
GUILD_MESSAGE_REACTIONS            | 
GUILD_MESSAGE_TYPING            | 
DIRECT_MESSAGES            | 
DIRECT_MESSAGE_REACTIONS            | 
DIRECT_MESSAGE_TYPING            | 
DEFAULTS            | 

#### `enum `[`ActionType`](#_action_8hpp_1af8dc58963c47b418fa215609369cc359) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
NONE            | 
USER_JOIN            | Action must be from the type GuildMember.
USER_LEAVE            | Action must be from the type GuildMember.
RESERVED_1            | 
RESERVED_2            | 
RESERVED_3            | 
RESERVED_4            | 
MESSAGE_CREATED            | 
MESSAGE_EDITED            | 
MESSAGE_DELETED            | 
TOTAL_ACTIONS            | 

#### `enum `[`ActivityType`](#_activity_8hpp_1afea4e24fffced8580cf8fc590c78b6f9) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
GAME            | 
STREAMING            | 
LISTENING            | 
CUSTOM            | 

#### `enum `[`ActivityFlags`](#_activity_8hpp_1adeb02e7495adc02a35a92125359684a2) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
INSTANCE            | 
JOIN            | 
SPECTATE            | 
JOIN_REQUEST            | 
SYNC            | 
PLAY            | 

#### `enum `[`ChannelTypes`](#_channel_8hpp_1a5612e2bc368a68a1148fca8ca3626dab) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
GUILD_TEXT            | 
DM            | 
GUILD_VOICE            | 
GROUP_DM            | 
GUILD_CATEGORY            | 
GUILD_NEWS            | 
GUILD_STORE            | 

#### `enum `[`DiscordClientErrorType`](#_discord_exception_8hpp_1aa67b29632eaf4c77805e72df72e20984) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
MISSING_PERMISSION            | Throws if your bot doesn't have the permission to execute an action inside a guild.
HTTP_ERROR            | There was an error with the request.
PARAMETER_IS_NULL            | Throws if a required parameter is a nullptr.
MISSING_USER_REF            | Throws if a user reference is null.
ACTION_ALREADY_REG            | Throws if the given action is already registered.

#### `enum `[`MentionTypes`](#_message_8hpp_1a9c086f16d969841310fc96c9d8d332e8) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
USER            | 
NICKNAME            | 
CHANNEL            | 
ROLE            | 
EMOJI            | 
CUSTOM_EMOJI            | 
CUSTOM_ANIM_EMOJI            | 

#### `enum `[`OnlineState`](#_online_state_8hpp_1a9516131127215088437b9032d8cfc808) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
ONLINE            | 
DND            | 
IDLE            | 
INVISIBLE            | 
OFFLINE            | 

Online state of the bot.

#### `enum `[`Permission`](#_role_8hpp_1a2a6920ddf042babc0b2bd58c27497836) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
CREATE_INSTANT_INVITE            | Allows creation of instant invites, T, V.
KICK_MEMBERS            | Allows kicking members.
BAN_MEMBERS            | Allows banning members.
ADMINISTRATOR            | Allows all permissions and bypasses channel permission overwrites.
MANAGE_CHANNELS            | Allows management and editing of channels T, V.
MANAGE_GUILD            | Allows management and editing of the guild.
ADD_REACTIONS            | Allows for the addition of reactions to messages T.
VIEW_AUDIT_LOG            | Allows for viewing of audit logs.
PRIORITY_SPEAKER            | Allows for using priority speaker in a voice channel V.
STREAM            | Allows the user to go live V.
VIEW_CHANNEL            | Allows guild members to view a channel, which includes reading messages in text channels T, V.
SEND_MESSAGES            | Allows for sending messages in a channel T.
SEND_TTS_MESSAGES            | Allows for sending of /tts messages T.
MANAGE_MESSAGES            | Allows for deletion of other users messages T.
EMBED_LINKS            | Links sent by users with this permission will be auto-embedded T.
ATTACH_FILES            | Allows for uploading images and files T.
READ_MESSAGE_HISTORY            | Allows for reading of message history T.
MENTION_EVERYONE            | Allows for using the @everyone tag to notify all users in a channel, and the @here tag to notify all online users in a channel T.
USE_EXTERNAL_EMOJIS            | Allows the usage of custom emojis from other servers T.
VIEW_GUILD_INSIGHTS            | Allows for viewing guild insights.
CONNECT            | Allows for joining of a voice channel V.
SPEAK            | Allows for speaking in a voice channel V.
MUTE_MEMBERS            | Allows for muting members in a voice channel V.
DEAFEN_MEMBERS            | Allows for deafening of members in a voice channel V.
MOVE_MEMBERS            | Allows for moving of members between voice channels V.
USE_VAD            | Allows for using voice-activity-detection in a voice channel V.
CHANGE_NICKNAME            | Allows for modification of own nickname.
MANAGE_NICKNAMES            | Allows for modification of other users nicknames.
MANAGE_ROLES            | Allows management and editing of roles T, V.
MANAGE_WEBHOOKS            | Allows management and editing of webhooks T, V.
MANAGE_EMOJIS            | Allows management and editing of emojis.

Permission bits for different roles. For more info see [here](https://discord.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags).

#### `enum `[`UserFlags`](#_user_8hpp_1a8733362fa0116c52af53b3bed9d27cb7) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
NONE            | 
DISCORD_EMPLOYEE            | 
DISCORD_PARTNER            | 
HYPESQUAD_EVENTS            | 
BUG_HUNTER_LEVEL_1            | 
HOUSE_BRAVERY            | 
HOUSE_BRILLIANCE            | 
HOUSE_BALANCE            | 
EARLY_SUPPORTER            | 
TEAM_USER            | 
SYSTEM            | 
BUG_HUNTER_LEVEL_2            | 
VERIFIED_BOT            | 
VERIFIED_BOT_DEVELOPER            | 

#### `enum `[`PremiumTypes`](#_user_8hpp_1a87f15d92880eed83d467a131ee2e09c6) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
NONE            | 
NITRO_CLASSIC            | 
NITRO            | 

#### `public DISCORDBOT_EXPORT std::string `[`AccessModeToString`](#_i_controller_8hpp_1a2aad6e8baf284e7d851df1043b7fb3a8)`(AccessMode Mode)` 

#### `public inline Intent `[`operator|`](#_i_discord_client_8hpp_1a694e838599e3ec1962b81f6823459540)`(Intent lhs,Intent rhs)` 

#### `public inline ActionType `[`operator|`](#_action_8hpp_1a46be810c8ef024bf6f55b1e0bb0d52e0)`(ActionType lhs,ActionType rhs)` 

#### `public inline ActionType `[`operator&`](#_action_8hpp_1ae3899d8542986fa730eb1cc827433622)`(ActionType lhs,ActionType rhs)` 

#### `public inline ActivityFlags `[`operator|`](#_activity_8hpp_1ae682e579e94012b6a65acadef1386af3)`(ActivityFlags lhs,ActivityFlags rhs)` 

#### `public template<>`  <br/>`inline rT `[`operator+`](#atomic_8hpp_1aa2e0cea3bc3a6761f9a3a313dc61ae04)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)` 

#### `public template<>`  <br/>`inline rT `[`operator-`](#atomic_8hpp_1aeac9a6ac057656957009cc1fa4d775d0)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)` 

#### `public template<>`  <br/>`inline rT `[`operator*`](#atomic_8hpp_1aa5199490dda59fbd6f4255daebc764cf)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)` 

#### `public template<>`  <br/>`inline rT `[`operator/`](#atomic_8hpp_1ad9384c0fad170a4854489b1dd4c071be)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)` 

#### `public template<>`  <br/>`inline bool `[`operator==`](#atomic_8hpp_1a50d50529f9cccba00e614318a17decf1)`(const lT & lhs,const `[`atomic`](#class_discord_bot_1_1atomic)`< rT > & rhs)` 

#### `public template<>`  <br/>`inline std::ostream & `[`operator<<`](#atomic_8hpp_1a1621fb09e7f28c59bb5942acbd1ac66e)`(std::ostream & of,const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)` 

#### `public template<>`  <br/>`inline std::istream & `[`operator>>`](#atomic_8hpp_1a113a17affc0bc066517b3f2a9c251216)`(std::istream & in,`[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)` 

#### `public inline Permission `[`operator|`](#_role_8hpp_1a6f4b5b69e2b5ef40850362e97b873196)`(Permission lhs,Permission rhs)` 

#### `public inline Permission `[`operator&`](#_role_8hpp_1a27c2bcc0e4b1411321261f35931ce2e8)`(Permission lhs,Permission rhs)` 

# class `DiscordBot::atomic` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`atomic`](#class_discord_bot_1_1atomic_1aadb1ad5c71db0b803c4b72511a1861fc)`()` | 
`public inline  `[`atomic`](#class_discord_bot_1_1atomic_1a974f9cdf216d0006fae9e99c7de512ae)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & val)` | 
`public inline  `[`operator T`](#class_discord_bot_1_1atomic_1a6d8b9e36c4e046d5fef460054a210932)`() const noexcept` | 
`public inline `[`atomic`](#class_discord_bot_1_1atomic)` & `[`operator=`](#class_discord_bot_1_1atomic_1a327470853ce3d855fd6658265c1a4ad2)`(const T & val)` | 
`public inline `[`atomic`](#class_discord_bot_1_1atomic)` & `[`operator=`](#class_discord_bot_1_1atomic_1a6d4320d4ab8edb8e1fb733ff28ff6bbd)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & val)` | 
`public inline bool `[`operator==`](#class_discord_bot_1_1atomic_1a0460d6015840fc0c83834ea228816baf)`(const T & rhs)` | 
`public inline bool `[`operator==`](#class_discord_bot_1_1atomic_1acbe31c2a492b80429933f2115b62e90b)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)` | 
`public inline bool `[`operator!=`](#class_discord_bot_1_1atomic_1ac0195dc6d0f9139e7e0b6f5817efa6d7)`(const T & rhs)` | 
`public inline bool `[`operator!=`](#class_discord_bot_1_1atomic_1a92200979631efeb6eb0895872543a610)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)` | 
`public inline T `[`load`](#class_discord_bot_1_1atomic_1ac6e0506091ab68eb9a95bc9646cda299)`() const noexcept` | 
`public inline locked_ref `[`operator->`](#class_discord_bot_1_1atomic_1a8e73ab6a153675ae2fea0217f4ac0fb6)`()` | 
`public inline  `[`~atomic`](#class_discord_bot_1_1atomic_1abaf4c2d30d6c8b9828b671e43ebbb17f)`()` | 

## Members

#### `public inline  `[`atomic`](#class_discord_bot_1_1atomic_1aadb1ad5c71db0b803c4b72511a1861fc)`()` 

#### `public inline  `[`atomic`](#class_discord_bot_1_1atomic_1a974f9cdf216d0006fae9e99c7de512ae)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & val)` 

#### `public inline  `[`operator T`](#class_discord_bot_1_1atomic_1a6d8b9e36c4e046d5fef460054a210932)`() const noexcept` 

#### `public inline `[`atomic`](#class_discord_bot_1_1atomic)` & `[`operator=`](#class_discord_bot_1_1atomic_1a327470853ce3d855fd6658265c1a4ad2)`(const T & val)` 

#### `public inline `[`atomic`](#class_discord_bot_1_1atomic)` & `[`operator=`](#class_discord_bot_1_1atomic_1a6d4320d4ab8edb8e1fb733ff28ff6bbd)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & val)` 

#### `public inline bool `[`operator==`](#class_discord_bot_1_1atomic_1a0460d6015840fc0c83834ea228816baf)`(const T & rhs)` 

#### `public inline bool `[`operator==`](#class_discord_bot_1_1atomic_1acbe31c2a492b80429933f2115b62e90b)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)` 

#### `public inline bool `[`operator!=`](#class_discord_bot_1_1atomic_1ac0195dc6d0f9139e7e0b6f5817efa6d7)`(const T & rhs)` 

#### `public inline bool `[`operator!=`](#class_discord_bot_1_1atomic_1a92200979631efeb6eb0895872543a610)`(const `[`atomic`](#class_discord_bot_1_1atomic)`< T > & rhs)` 

#### `public inline T `[`load`](#class_discord_bot_1_1atomic_1ac6e0506091ab68eb9a95bc9646cda299)`() const noexcept` 

#### `public inline locked_ref `[`operator->`](#class_discord_bot_1_1atomic_1a8e73ab6a153675ae2fea0217f4ac0fb6)`()` 

#### `public inline  `[`~atomic`](#class_discord_bot_1_1atomic_1abaf4c2d30d6c8b9828b671e43ebbb17f)`()` 

# class `DiscordBot::CAction` 

```
class DiscordBot::CAction
  : public DiscordBot::IAction
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CAction`](#class_discord_bot_1_1_c_action_1ae614d64d1cdc12c3b8c4d2ee9905cd65)`(ActionType Types)` | 
`public inline virtual bool `[`Filter`](#class_discord_bot_1_1_c_action_1ae9ef7471eb0a3b856e18ffc8102d1982)`(ActionType Type,Channel c,T val)` | Filters the current event and checks if this event should be fired.
`public void `[`FireAction`](#class_discord_bot_1_1_c_action_1a933055642967e0860be80008c6b9af6c)`(ActionType Type,Channel c,T val)` | Fires/executes the action. Here you can wirte your logic.
`public virtual  `[`~CAction`](#class_discord_bot_1_1_c_action_1a29318f94bc88856cd0f1a2f341c3ead2)`() = default` | 

## Members

#### `public inline  `[`CAction`](#class_discord_bot_1_1_c_action_1ae614d64d1cdc12c3b8c4d2ee9905cd65)`(ActionType Types)` 

#### `public inline virtual bool `[`Filter`](#class_discord_bot_1_1_c_action_1ae9ef7471eb0a3b856e18ffc8102d1982)`(ActionType Type,Channel c,T val)` 

Filters the current event and checks if this event should be fired.

#### Parameters
* `Type` Type of the action 

* `c` Channel which triggered this action 

* `val` Discord object which had triggered the channel.

#### Returns
Returns true if the event should be fired.

#### `public void `[`FireAction`](#class_discord_bot_1_1_c_action_1a933055642967e0860be80008c6b9af6c)`(ActionType Type,Channel c,T val)` 

Fires/executes the action. Here you can wirte your logic.

#### Parameters
* `Type` Type of the action 

* `c` Channel which triggered this action 

* `val` Discord object which had triggered the channel.

#### `public virtual  `[`~CAction`](#class_discord_bot_1_1_c_action_1a29318f94bc88856cd0f1a2f341c3ead2)`() = default` 

# class `DiscordBot::CActivity` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_activity_1ae731d2a9295178ebb962e24cfa4b5c94) | 
`public ActivityType `[`Type`](#class_discord_bot_1_1_c_activity_1a4e55628b53e7a4d868acf400ca99ffbf) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`URL`](#class_discord_bot_1_1_c_activity_1a6b33ace92afa4e7386bd2657c2c9eba8) | 
`public std::atomic< int > `[`CreatedAt`](#class_discord_bot_1_1_c_activity_1a541748dcd4b4c3bbd0cd9593ed75a7d8) | 
`public std::atomic< int > `[`StartTime`](#class_discord_bot_1_1_c_activity_1a906592f8e04410257210436cc1881195) | 
`public std::atomic< int > `[`EndTime`](#class_discord_bot_1_1_c_activity_1a2fee0de64dcd00641acb0d0e9ef6ea00) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`AppID`](#class_discord_bot_1_1_c_activity_1aa15908d0d6891aa8ada7557d704803f5) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Details`](#class_discord_bot_1_1_c_activity_1ae0ebf4c26eac01d4749eeaaa080ded93) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`State`](#class_discord_bot_1_1_c_activity_1a2f2de04cd86f0cf2c3d573627adffeed) | 
`public Party `[`PartyObject`](#class_discord_bot_1_1_c_activity_1a7078aa2046d9f1e35aa4d8ed9aa788f3) | 
`public Secrets `[`Secret`](#class_discord_bot_1_1_c_activity_1aa3e0517d4aa6eeac0a1eb4666cdd8fe7) | 
`public std::atomic< bool > `[`Instance`](#class_discord_bot_1_1_c_activity_1a68b03fc39ba5c6b41386db0284fc8672) | 
`public ActivityFlags `[`Flags`](#class_discord_bot_1_1_c_activity_1a60af55a0a9432f1aed5958ebebc4bf50) | 
`public inline  `[`CActivity`](#class_discord_bot_1_1_c_activity_1adb686634e0d2a1af020af501f63e84f5)`()` | 
`public inline  `[`~CActivity`](#class_discord_bot_1_1_c_activity_1a025d5218a980de38c32eeb3cdd2eb486)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_activity_1ae731d2a9295178ebb962e24cfa4b5c94) 

#### `public ActivityType `[`Type`](#class_discord_bot_1_1_c_activity_1a4e55628b53e7a4d868acf400ca99ffbf) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`URL`](#class_discord_bot_1_1_c_activity_1a6b33ace92afa4e7386bd2657c2c9eba8) 

#### `public std::atomic< int > `[`CreatedAt`](#class_discord_bot_1_1_c_activity_1a541748dcd4b4c3bbd0cd9593ed75a7d8) 

#### `public std::atomic< int > `[`StartTime`](#class_discord_bot_1_1_c_activity_1a906592f8e04410257210436cc1881195) 

#### `public std::atomic< int > `[`EndTime`](#class_discord_bot_1_1_c_activity_1a2fee0de64dcd00641acb0d0e9ef6ea00) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`AppID`](#class_discord_bot_1_1_c_activity_1aa15908d0d6891aa8ada7557d704803f5) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Details`](#class_discord_bot_1_1_c_activity_1ae0ebf4c26eac01d4749eeaaa080ded93) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`State`](#class_discord_bot_1_1_c_activity_1a2f2de04cd86f0cf2c3d573627adffeed) 

#### `public Party `[`PartyObject`](#class_discord_bot_1_1_c_activity_1a7078aa2046d9f1e35aa4d8ed9aa788f3) 

#### `public Secrets `[`Secret`](#class_discord_bot_1_1_c_activity_1aa3e0517d4aa6eeac0a1eb4666cdd8fe7) 

#### `public std::atomic< bool > `[`Instance`](#class_discord_bot_1_1_c_activity_1a68b03fc39ba5c6b41386db0284fc8672) 

#### `public ActivityFlags `[`Flags`](#class_discord_bot_1_1_c_activity_1a60af55a0a9432f1aed5958ebebc4bf50) 

#### `public inline  `[`CActivity`](#class_discord_bot_1_1_c_activity_1adb686634e0d2a1af020af501f63e84f5)`()` 

#### `public inline  `[`~CActivity`](#class_discord_bot_1_1_c_activity_1a025d5218a980de38c32eeb3cdd2eb486)`()` 

# class `DiscordBot::CChannel` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_channel_1a21292b53a22a04cd84cbf85428f7f25c) | 
`public ChannelTypes `[`Type`](#class_discord_bot_1_1_c_channel_1a5d6593ba0f55f1ebb8d0a17183e7c805) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`GuildID`](#class_discord_bot_1_1_c_channel_1ac7b290ef07e6e429320ef16ab7653636) | 
`public std::atomic< int > `[`Position`](#class_discord_bot_1_1_c_channel_1ac2833c9eea08930706a9ce1de7d70e38) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< PermissionOverwrites > > `[`Overwrites`](#class_discord_bot_1_1_c_channel_1a9dd7313dfce8a5bdb1134289c7cac996) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_channel_1a1fe49f9c7107a3020e9730cde360de74) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Topic`](#class_discord_bot_1_1_c_channel_1aa793cc7ad57445005804af9401dfe86c) | 
`public std::atomic< bool > `[`NSFW`](#class_discord_bot_1_1_c_channel_1ab10e8c4748ad2a5efcb2a2ce043567ff) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`LastMessageID`](#class_discord_bot_1_1_c_channel_1ae9687565d23bf87ca31bb41b43d84f6d) | 
`public std::atomic< int > `[`Bitrate`](#class_discord_bot_1_1_c_channel_1a6492e7973e5968298b76e901f0eaeb0c) | 
`public std::atomic< int > `[`UserLimit`](#class_discord_bot_1_1_c_channel_1a80628ce0725ac075ecee2f0698c1fd46) | 
`public std::atomic< int > `[`RateLimit`](#class_discord_bot_1_1_c_channel_1ab490ca86f1e36a5d9922e48097eb12e2) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< User > > `[`Recipients`](#class_discord_bot_1_1_c_channel_1a657ea5951e13e4710ed4d3fc585d785b) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Icon`](#class_discord_bot_1_1_c_channel_1ad34e89dc58ae141f92b3db96173ff8ac) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`OwnerID`](#class_discord_bot_1_1_c_channel_1ab22442ffabc73f00d828a14289936461) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`AppID`](#class_discord_bot_1_1_c_channel_1ab1492e850a82a4fb57a7b3de0b20d9d8) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ParentID`](#class_discord_bot_1_1_c_channel_1aa94b6f9abb9d40c479aa2a61463ad1d3) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`LastPinTimestamp`](#class_discord_bot_1_1_c_channel_1ae8cf69ddc0ebaac56009a59bfa7619f7) | 
`public inline  `[`CChannel`](#class_discord_bot_1_1_c_channel_1a38a94f999a129090069c7c00a250acae)`()` | 
`public inline  `[`~CChannel`](#class_discord_bot_1_1_c_channel_1a5c6ff1f1ecea7fcc509638a4a271e9ef)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_channel_1a21292b53a22a04cd84cbf85428f7f25c) 

#### `public ChannelTypes `[`Type`](#class_discord_bot_1_1_c_channel_1a5d6593ba0f55f1ebb8d0a17183e7c805) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`GuildID`](#class_discord_bot_1_1_c_channel_1ac7b290ef07e6e429320ef16ab7653636) 

#### `public std::atomic< int > `[`Position`](#class_discord_bot_1_1_c_channel_1ac2833c9eea08930706a9ce1de7d70e38) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< PermissionOverwrites > > `[`Overwrites`](#class_discord_bot_1_1_c_channel_1a9dd7313dfce8a5bdb1134289c7cac996) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_channel_1a1fe49f9c7107a3020e9730cde360de74) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Topic`](#class_discord_bot_1_1_c_channel_1aa793cc7ad57445005804af9401dfe86c) 

#### `public std::atomic< bool > `[`NSFW`](#class_discord_bot_1_1_c_channel_1ab10e8c4748ad2a5efcb2a2ce043567ff) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`LastMessageID`](#class_discord_bot_1_1_c_channel_1ae9687565d23bf87ca31bb41b43d84f6d) 

#### `public std::atomic< int > `[`Bitrate`](#class_discord_bot_1_1_c_channel_1a6492e7973e5968298b76e901f0eaeb0c) 

#### `public std::atomic< int > `[`UserLimit`](#class_discord_bot_1_1_c_channel_1a80628ce0725ac075ecee2f0698c1fd46) 

#### `public std::atomic< int > `[`RateLimit`](#class_discord_bot_1_1_c_channel_1ab490ca86f1e36a5d9922e48097eb12e2) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< User > > `[`Recipients`](#class_discord_bot_1_1_c_channel_1a657ea5951e13e4710ed4d3fc585d785b) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Icon`](#class_discord_bot_1_1_c_channel_1ad34e89dc58ae141f92b3db96173ff8ac) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`OwnerID`](#class_discord_bot_1_1_c_channel_1ab22442ffabc73f00d828a14289936461) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`AppID`](#class_discord_bot_1_1_c_channel_1ab1492e850a82a4fb57a7b3de0b20d9d8) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ParentID`](#class_discord_bot_1_1_c_channel_1aa94b6f9abb9d40c479aa2a61463ad1d3) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`LastPinTimestamp`](#class_discord_bot_1_1_c_channel_1ae8cf69ddc0ebaac56009a59bfa7619f7) 

#### `public inline  `[`CChannel`](#class_discord_bot_1_1_c_channel_1a38a94f999a129090069c7c00a250acae)`()` 

#### `public inline  `[`~CChannel`](#class_discord_bot_1_1_c_channel_1a5c6ff1f1ecea7fcc509638a4a271e9ef)`()` 

# class `DiscordBot::CCommandContext` 

Contains all informations about a command which was sended.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Message `[`Msg`](#class_discord_bot_1_1_c_command_context_1a2e554e28998db03bd0e3736494b2e181) | Message wich contains the command.
`public std::string `[`Command`](#class_discord_bot_1_1_c_command_context_1ab0075b1898cc6d3328e15e4fe799eced) | Command without prefix.
`public std::vector< std::string > `[`Params`](#class_discord_bot_1_1_c_command_context_1ac6de7d3726de2bd14de9e291a0364c2c) | Command parameters.
`public  `[`CCommandContext`](#class_discord_bot_1_1_c_command_context_1a7523aa165ed849976fc5f06822f3135c)`() = default` | 
`public  `[`~CCommandContext`](#class_discord_bot_1_1_c_command_context_1a1a57c609810b0b93b5016d80242837d2)`() = default` | 

## Members

#### `public Message `[`Msg`](#class_discord_bot_1_1_c_command_context_1a2e554e28998db03bd0e3736494b2e181) 

Message wich contains the command.

#### `public std::string `[`Command`](#class_discord_bot_1_1_c_command_context_1ab0075b1898cc6d3328e15e4fe799eced) 

Command without prefix.

#### `public std::vector< std::string > `[`Params`](#class_discord_bot_1_1_c_command_context_1ac6de7d3726de2bd14de9e291a0364c2c) 

Command parameters.

#### `public  `[`CCommandContext`](#class_discord_bot_1_1_c_command_context_1a7523aa165ed849976fc5f06822f3135c)`() = default` 

#### `public  `[`~CCommandContext`](#class_discord_bot_1_1_c_command_context_1a1a57c609810b0b93b5016d80242837d2)`() = default` 

# class `DiscordBot::CDiscordClientException` 

```
class DiscordBot::CDiscordClientException
  : public exception
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CDiscordClientException`](#class_discord_bot_1_1_c_discord_client_exception_1a9725fae676870893f92231fe0ac973a9)`()` | 
`public inline  `[`CDiscordClientException`](#class_discord_bot_1_1_c_discord_client_exception_1a901a21a64f2d2233595a7a49e0e7542d)`(DiscordClientErrorType Type)` | 
`public inline  `[`CDiscordClientException`](#class_discord_bot_1_1_c_discord_client_exception_1a4490c6dd8eb45cb2fac5484ffb2d044b)`(const std::string & Msg,DiscordClientErrorType Type)` | 
`public inline const char * `[`what`](#class_discord_bot_1_1_c_discord_client_exception_1ac9c652acec5956b4587a6487bba087e7)`() const` | 
`public inline DiscordClientErrorType `[`ErrType`](#class_discord_bot_1_1_c_discord_client_exception_1a91ca186d03f94341be39661ef901075c)`() const noexcept` | 

## Members

#### `public inline  `[`CDiscordClientException`](#class_discord_bot_1_1_c_discord_client_exception_1a9725fae676870893f92231fe0ac973a9)`()` 

#### `public inline  `[`CDiscordClientException`](#class_discord_bot_1_1_c_discord_client_exception_1a901a21a64f2d2233595a7a49e0e7542d)`(DiscordClientErrorType Type)` 

#### `public inline  `[`CDiscordClientException`](#class_discord_bot_1_1_c_discord_client_exception_1a4490c6dd8eb45cb2fac5484ffb2d044b)`(const std::string & Msg,DiscordClientErrorType Type)` 

#### `public inline const char * `[`what`](#class_discord_bot_1_1_c_discord_client_exception_1ac9c652acec5956b4587a6487bba087e7)`() const` 

#### `public inline DiscordClientErrorType `[`ErrType`](#class_discord_bot_1_1_c_discord_client_exception_1a91ca186d03f94341be39661ef901075c)`() const noexcept` 

# class `DiscordBot::CEmbed` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Title`](#class_discord_bot_1_1_c_embed_1aaefc139934d2a414006f5548fd17c0c5) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Description`](#class_discord_bot_1_1_c_embed_1a860c121f5a316025984d59c775ca7951) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Type`](#class_discord_bot_1_1_c_embed_1a93d7eac9b0324b71d2fe48c0bc103f14) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`URL`](#class_discord_bot_1_1_c_embed_1a997327f808d30d39c4e130eb74512776) | 
`public inline  `[`CEmbed`](#class_discord_bot_1_1_c_embed_1a4af52da6f597d87bbe45e6c94be35780)`()` | 
`public inline  `[`~CEmbed`](#class_discord_bot_1_1_c_embed_1a05c66d06b72a282f910fe2298e7663de)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Title`](#class_discord_bot_1_1_c_embed_1aaefc139934d2a414006f5548fd17c0c5) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Description`](#class_discord_bot_1_1_c_embed_1a860c121f5a316025984d59c775ca7951) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Type`](#class_discord_bot_1_1_c_embed_1a93d7eac9b0324b71d2fe48c0bc103f14) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`URL`](#class_discord_bot_1_1_c_embed_1a997327f808d30d39c4e130eb74512776) 

#### `public inline  `[`CEmbed`](#class_discord_bot_1_1_c_embed_1a4af52da6f597d87bbe45e6c94be35780)`()` 

#### `public inline  `[`~CEmbed`](#class_discord_bot_1_1_c_embed_1a05c66d06b72a282f910fe2298e7663de)`()` 

# class `DiscordBot::CFactory` 

```
class DiscordBot::CFactory
  : public DiscordBot::IFactory< Base >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CFactory`](#class_discord_bot_1_1_c_factory_1a92cf93d136200cab8ad5caae52a64442)`(Tuple Params)` | 
`public inline virtual std::shared_ptr< Base > `[`Create`](#class_discord_bot_1_1_c_factory_1afd30441f469e9e6b43288d09e8fab0c5)`()` | 
`public inline  `[`~CFactory`](#class_discord_bot_1_1_c_factory_1a4f3706d61f0cf3d991c4f491a0a7899b)`()` | 

## Members

#### `public inline  `[`CFactory`](#class_discord_bot_1_1_c_factory_1a92cf93d136200cab8ad5caae52a64442)`(Tuple Params)` 

#### `public inline virtual std::shared_ptr< Base > `[`Create`](#class_discord_bot_1_1_c_factory_1afd30441f469e9e6b43288d09e8fab0c5)`()` 

#### `public inline  `[`~CFactory`](#class_discord_bot_1_1_c_factory_1a4f3706d61f0cf3d991c4f491a0a7899b)`()` 

# class `DiscordBot::CGuild` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_guild_1a0062c5e1b27a2bda49a5afad0895b7d5) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_guild_1a424f1fab6db3bde5ce16171f0de3271f) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Icon`](#class_discord_bot_1_1_c_guild_1af90ac3fff6b0fde9648ec28140b6d3c2) | 
`public GuildMember `[`Owner`](#class_discord_bot_1_1_c_guild_1abcede666d94631a460e363f0d032e81c) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::map< std::string, GuildMember > > `[`Members`](#class_discord_bot_1_1_c_guild_1a54aef55810189462a5f3af069b25d7a5) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::map< std::string, Channel > > `[`Channels`](#class_discord_bot_1_1_c_guild_1a6dd8bcf79c508c08cb3ffb0c91d14df4) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::map< std::string, Role > > `[`Roles`](#class_discord_bot_1_1_c_guild_1aa40eb1f0d8dd58f303a3a796e6f42355) | 
`public inline  `[`CGuild`](#class_discord_bot_1_1_c_guild_1a8c4703425a4559ee11645ae33eaee3ce)`()` | 
`public inline  `[`~CGuild`](#class_discord_bot_1_1_c_guild_1a4e89f0422a8215ecd752abe2b4901abe)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_guild_1a0062c5e1b27a2bda49a5afad0895b7d5) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_guild_1a424f1fab6db3bde5ce16171f0de3271f) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Icon`](#class_discord_bot_1_1_c_guild_1af90ac3fff6b0fde9648ec28140b6d3c2) 

#### `public GuildMember `[`Owner`](#class_discord_bot_1_1_c_guild_1abcede666d94631a460e363f0d032e81c) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::map< std::string, GuildMember > > `[`Members`](#class_discord_bot_1_1_c_guild_1a54aef55810189462a5f3af069b25d7a5) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::map< std::string, Channel > > `[`Channels`](#class_discord_bot_1_1_c_guild_1a6dd8bcf79c508c08cb3ffb0c91d14df4) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::map< std::string, Role > > `[`Roles`](#class_discord_bot_1_1_c_guild_1aa40eb1f0d8dd58f303a3a796e6f42355) 

#### `public inline  `[`CGuild`](#class_discord_bot_1_1_c_guild_1a8c4703425a4559ee11645ae33eaee3ce)`()` 

#### `public inline  `[`~CGuild`](#class_discord_bot_1_1_c_guild_1a4e89f0422a8215ecd752abe2b4901abe)`()` 

# class `DiscordBot::CGuildMember` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`GuildID`](#class_discord_bot_1_1_c_guild_member_1aa7909cfd782c32e75879c4b0ae468bf6) | 
`public User `[`UserRef`](#class_discord_bot_1_1_c_guild_member_1a57b426c7d9221fa30639bfd545c30cba) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Nick`](#class_discord_bot_1_1_c_guild_member_1aa26d5ff9fa1015cd213854dfcc59287d) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< Role > > `[`Roles`](#class_discord_bot_1_1_c_guild_member_1ac6e838d09fe8b3c0ef2c79d753358cc5) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`JoinedAt`](#class_discord_bot_1_1_c_guild_member_1ac90a5a013459a85d33bb567b490214cc) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`PremiumSince`](#class_discord_bot_1_1_c_guild_member_1a155cb033b0d5188ff036d0e9ef8e72da) | 
`public std::atomic< bool > `[`Deaf`](#class_discord_bot_1_1_c_guild_member_1a285c28353e2ba9fd2d02c631b8a1bf95) | 
`public std::atomic< bool > `[`Mute`](#class_discord_bot_1_1_c_guild_member_1acdd4a9c877f06092592a40c35badabe0) | 
`public VoiceState `[`State`](#class_discord_bot_1_1_c_guild_member_1a88cb6c1b62aeaea8ca67dfa486588c1e) | 
`public inline  `[`CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a31238936fedb23208a7275116eddb9ff)`()` | 
`public inline  `[`~CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a23f403be50a7aa70c5240e81d3602334)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`GuildID`](#class_discord_bot_1_1_c_guild_member_1aa7909cfd782c32e75879c4b0ae468bf6) 

#### `public User `[`UserRef`](#class_discord_bot_1_1_c_guild_member_1a57b426c7d9221fa30639bfd545c30cba) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Nick`](#class_discord_bot_1_1_c_guild_member_1aa26d5ff9fa1015cd213854dfcc59287d) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< Role > > `[`Roles`](#class_discord_bot_1_1_c_guild_member_1ac6e838d09fe8b3c0ef2c79d753358cc5) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`JoinedAt`](#class_discord_bot_1_1_c_guild_member_1ac90a5a013459a85d33bb567b490214cc) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`PremiumSince`](#class_discord_bot_1_1_c_guild_member_1a155cb033b0d5188ff036d0e9ef8e72da) 

#### `public std::atomic< bool > `[`Deaf`](#class_discord_bot_1_1_c_guild_member_1a285c28353e2ba9fd2d02c631b8a1bf95) 

#### `public std::atomic< bool > `[`Mute`](#class_discord_bot_1_1_c_guild_member_1acdd4a9c877f06092592a40c35badabe0) 

#### `public VoiceState `[`State`](#class_discord_bot_1_1_c_guild_member_1a88cb6c1b62aeaea8ca67dfa486588c1e) 

#### `public inline  `[`CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a31238936fedb23208a7275116eddb9ff)`()` 

#### `public inline  `[`~CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a23f403be50a7aa70c5240e81d3602334)`()` 

# class `DiscordBot::CMessage` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`ID`](#class_discord_bot_1_1_c_message_1a7a53bb31a9e5b4fd909180029da04635) | 
`public Channel `[`ChannelRef`](#class_discord_bot_1_1_c_message_1a8e26146cfc81b9d94346fa57aded3da3) | Could contain a dummy channel if this is a dm. Only the id field is filled.
`public Guild `[`GuildRef`](#class_discord_bot_1_1_c_message_1a9e56f2ac122f8e85bfdfa3ec0cb41cdf) | 
`public User `[`Author`](#class_discord_bot_1_1_c_message_1a478712162f52c1fd8eaceb34d37a7df4) | 
`public GuildMember `[`Member`](#class_discord_bot_1_1_c_message_1ae307f3d66e300f416fe900babcac02fe) | 
`public std::string `[`Content`](#class_discord_bot_1_1_c_message_1a9d8b5b19b2f2681bf667c12dded99408) | 
`public std::string `[`Timestamp`](#class_discord_bot_1_1_c_message_1aaef6e26d58cd5a2f6b022871c593c9c7) | 
`public std::string `[`EditedTimestamp`](#class_discord_bot_1_1_c_message_1a4a9a0e4a4225f8be7beecaab3fdb4da9) | 
`public bool `[`Mention`](#class_discord_bot_1_1_c_message_1aba8b8ad64a7290aad1cddec122ef0c8c) | 
`public std::vector< GuildMember > `[`Mentions`](#class_discord_bot_1_1_c_message_1ad48c8b4044df3f989ef93fd6fa4bf7f9) | Could contains dummy Guild Members if this is a dm. Only the UserRef field is filled.
`public std::vector< Role > `[`RoleMentions`](#class_discord_bot_1_1_c_message_1aeeb6771fc86ef115de41f62e5baddc15) | 
`public std::vector< Channel > `[`ChannelMentions`](#class_discord_bot_1_1_c_message_1a624e1bffdf87834effed25d717e29f7b) | Only textual channels that are visible to everyone.
`public inline  `[`CMessage`](#class_discord_bot_1_1_c_message_1a55fd3fbfdfe4afd71e33b9f90affedfe)`()` | 
`public std::vector< `[`SMention`](#struct_discord_bot_1_1_s_mention)` > `[`ParseParam`](#class_discord_bot_1_1_c_message_1a579e84e54c0ed7b030c689196313726a)`(const std::string & Param)` | Parses a parameter for the Discords messaging format. [https://discord.com/developers/docs/reference#message-formatting](https://discord.com/developers/docs/reference#message-formatting).
`public inline  `[`~CMessage`](#class_discord_bot_1_1_c_message_1aec198de03a27cfc7e002a500e57dfeaa)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_message_1a7a53bb31a9e5b4fd909180029da04635) 

#### `public Channel `[`ChannelRef`](#class_discord_bot_1_1_c_message_1a8e26146cfc81b9d94346fa57aded3da3) 

Could contain a dummy channel if this is a dm. Only the id field is filled.

#### `public Guild `[`GuildRef`](#class_discord_bot_1_1_c_message_1a9e56f2ac122f8e85bfdfa3ec0cb41cdf) 

#### `public User `[`Author`](#class_discord_bot_1_1_c_message_1a478712162f52c1fd8eaceb34d37a7df4) 

#### `public GuildMember `[`Member`](#class_discord_bot_1_1_c_message_1ae307f3d66e300f416fe900babcac02fe) 

#### `public std::string `[`Content`](#class_discord_bot_1_1_c_message_1a9d8b5b19b2f2681bf667c12dded99408) 

#### `public std::string `[`Timestamp`](#class_discord_bot_1_1_c_message_1aaef6e26d58cd5a2f6b022871c593c9c7) 

#### `public std::string `[`EditedTimestamp`](#class_discord_bot_1_1_c_message_1a4a9a0e4a4225f8be7beecaab3fdb4da9) 

#### `public bool `[`Mention`](#class_discord_bot_1_1_c_message_1aba8b8ad64a7290aad1cddec122ef0c8c) 

#### `public std::vector< GuildMember > `[`Mentions`](#class_discord_bot_1_1_c_message_1ad48c8b4044df3f989ef93fd6fa4bf7f9) 

Could contains dummy Guild Members if this is a dm. Only the UserRef field is filled.

#### `public std::vector< Role > `[`RoleMentions`](#class_discord_bot_1_1_c_message_1aeeb6771fc86ef115de41f62e5baddc15) 

#### `public std::vector< Channel > `[`ChannelMentions`](#class_discord_bot_1_1_c_message_1a624e1bffdf87834effed25d717e29f7b) 

Only textual channels that are visible to everyone.

#### `public inline  `[`CMessage`](#class_discord_bot_1_1_c_message_1a55fd3fbfdfe4afd71e33b9f90affedfe)`()` 

#### `public std::vector< `[`SMention`](#struct_discord_bot_1_1_s_mention)` > `[`ParseParam`](#class_discord_bot_1_1_c_message_1a579e84e54c0ed7b030c689196313726a)`(const std::string & Param)` 

Parses a parameter for the Discords messaging format. [https://discord.com/developers/docs/reference#message-formatting](https://discord.com/developers/docs/reference#message-formatting).

#### Returns
Returns a list of mentions.

#### `public inline  `[`~CMessage`](#class_discord_bot_1_1_c_message_1aec198de03a27cfc7e002a500e57dfeaa)`()` 

# class `DiscordBot::CModifyChannel` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel_1a4099125c50ccdb4435e8db1899db02d4)`()` | 
`public inline  `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel_1ac985aced203f16adf2ecd8176532e017)`(Channel ChannelRef)` | 
`public inline void `[`SetChannelRef`](#class_discord_bot_1_1_c_modify_channel_1a3cfb98bb3f20c09ce5c4db3939628949)`(Channel ChannelRef)` | 
`public inline Channel `[`GetChannelRef`](#class_discord_bot_1_1_c_modify_channel_1a6346fbf66fd01fc6cfebc6ddbdacfa59)`() const` | 
`public inline void `[`SetName`](#class_discord_bot_1_1_c_modify_channel_1aed069b6c155351b969220098daae07c6)`(std::string Name)` | 
`public inline void `[`SetType`](#class_discord_bot_1_1_c_modify_channel_1a860917ea2aa9237d5bb274507fb742c4)`(ChannelTypes Type)` | 
`public inline void `[`SetPosition`](#class_discord_bot_1_1_c_modify_channel_1a42b8f25cb4fd2d79b6d77593c275253b)`(int Position)` | 
`public inline void `[`SetTopic`](#class_discord_bot_1_1_c_modify_channel_1aafb74187722f5f6c047104071526a4fe)`(std::string Topic)` | 
`public inline void `[`SetNSFW`](#class_discord_bot_1_1_c_modify_channel_1a054fef37bd3c22ea299bca70ecdfe1dd)`(bool NSFW)` | 
`public inline void `[`SetRateLimitUser`](#class_discord_bot_1_1_c_modify_channel_1ad7deb18e2283977e7a461fc193cb248c)`(int RateLimitUser)` | 
`public inline void `[`SetBitrate`](#class_discord_bot_1_1_c_modify_channel_1ac5a141568b52e9485144d58b5398d9e7)`(int Bitrate)` | 
`public inline void `[`SetUserLimit`](#class_discord_bot_1_1_c_modify_channel_1a2b781622ee8e0289c5caff0e4581cdfa)`(int UserLimit)` | 
`public inline void `[`SetPermOverwrites`](#class_discord_bot_1_1_c_modify_channel_1a48df386a5bcc760f884c2d8e7dab401d)`(std::vector< PermissionOverwrites > PermOverwrites)` | 
`public inline std::vector< PermissionOverwrites > `[`GetOverwrites`](#class_discord_bot_1_1_c_modify_channel_1ab7df91ad9b30edbe1d8803ba8d52d0a2)`() const` | 
`public inline bool `[`HasOverwrites`](#class_discord_bot_1_1_c_modify_channel_1aa01d12a19b407c5a7365c6712f6e74d8)`() const` | 
`public inline void `[`SetCategorie`](#class_discord_bot_1_1_c_modify_channel_1ad700474365c1b6cb997c887f20148aed)`(Channel Categorie)` | 
`public inline std::map< std::string, std::string > `[`GetValues`](#class_discord_bot_1_1_c_modify_channel_1a0b30bf2d0c751f2b7f567a076926c26b)`() const` | 
`public inline  `[`~CModifyChannel`](#class_discord_bot_1_1_c_modify_channel_1aad9b6980f012380e1eed9f4d4b098739)`()` | 

## Members

#### `public inline  `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel_1a4099125c50ccdb4435e8db1899db02d4)`()` 

#### `public inline  `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel_1ac985aced203f16adf2ecd8176532e017)`(Channel ChannelRef)` 

#### `public inline void `[`SetChannelRef`](#class_discord_bot_1_1_c_modify_channel_1a3cfb98bb3f20c09ce5c4db3939628949)`(Channel ChannelRef)` 

#### `public inline Channel `[`GetChannelRef`](#class_discord_bot_1_1_c_modify_channel_1a6346fbf66fd01fc6cfebc6ddbdacfa59)`() const` 

#### `public inline void `[`SetName`](#class_discord_bot_1_1_c_modify_channel_1aed069b6c155351b969220098daae07c6)`(std::string Name)` 

#### `public inline void `[`SetType`](#class_discord_bot_1_1_c_modify_channel_1a860917ea2aa9237d5bb274507fb742c4)`(ChannelTypes Type)` 

#### `public inline void `[`SetPosition`](#class_discord_bot_1_1_c_modify_channel_1a42b8f25cb4fd2d79b6d77593c275253b)`(int Position)` 

#### `public inline void `[`SetTopic`](#class_discord_bot_1_1_c_modify_channel_1aafb74187722f5f6c047104071526a4fe)`(std::string Topic)` 

#### `public inline void `[`SetNSFW`](#class_discord_bot_1_1_c_modify_channel_1a054fef37bd3c22ea299bca70ecdfe1dd)`(bool NSFW)` 

#### `public inline void `[`SetRateLimitUser`](#class_discord_bot_1_1_c_modify_channel_1ad7deb18e2283977e7a461fc193cb248c)`(int RateLimitUser)` 

#### `public inline void `[`SetBitrate`](#class_discord_bot_1_1_c_modify_channel_1ac5a141568b52e9485144d58b5398d9e7)`(int Bitrate)` 

#### `public inline void `[`SetUserLimit`](#class_discord_bot_1_1_c_modify_channel_1a2b781622ee8e0289c5caff0e4581cdfa)`(int UserLimit)` 

#### `public inline void `[`SetPermOverwrites`](#class_discord_bot_1_1_c_modify_channel_1a48df386a5bcc760f884c2d8e7dab401d)`(std::vector< PermissionOverwrites > PermOverwrites)` 

#### `public inline std::vector< PermissionOverwrites > `[`GetOverwrites`](#class_discord_bot_1_1_c_modify_channel_1ab7df91ad9b30edbe1d8803ba8d52d0a2)`() const` 

#### `public inline bool `[`HasOverwrites`](#class_discord_bot_1_1_c_modify_channel_1aa01d12a19b407c5a7365c6712f6e74d8)`() const` 

#### `public inline void `[`SetCategorie`](#class_discord_bot_1_1_c_modify_channel_1ad700474365c1b6cb997c887f20148aed)`(Channel Categorie)` 

#### `public inline std::map< std::string, std::string > `[`GetValues`](#class_discord_bot_1_1_c_modify_channel_1a0b30bf2d0c751f2b7f567a076926c26b)`() const` 

#### `public inline  `[`~CModifyChannel`](#class_discord_bot_1_1_c_modify_channel_1aad9b6980f012380e1eed9f4d4b098739)`()` 

# class `DiscordBot::CModifyMember` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CModifyMember`](#class_discord_bot_1_1_c_modify_member_1a82b4b753b0b4ec8bca08b3169107279f)`()` | 
`public inline  `[`CModifyMember`](#class_discord_bot_1_1_c_modify_member_1a40622fec3e1c9f101b78c44019c95c0e)`(User userRef)` | 
`public inline User `[`GetUserRef`](#class_discord_bot_1_1_c_modify_member_1ab89e63e1e0b5bd46d49b69c212d32de2)`() const` | 
`public inline void `[`SetUserRef`](#class_discord_bot_1_1_c_modify_member_1a35150e979a36b6cef29e6f38c7d0db95)`(User UserRef)` | Sets the user to modify.
`public inline void `[`SetNick`](#class_discord_bot_1_1_c_modify_member_1a8a74a29d0fa899325e0fdcadb093e413)`(std::string Nick)` | Sets the new nickname of a user.
`public inline std::vector< Role > `[`GetRoles`](#class_discord_bot_1_1_c_modify_member_1a8619847fc3003899eb54c009f58e784b)`() const` | 
`public inline void `[`SetRoles`](#class_discord_bot_1_1_c_modify_member_1add5fbef00dda88dd4f0bd7c4f8e71d2b)`(std::vector< Role > Roles)` | Sets the roles of a user.
`public inline void `[`SetDeaf`](#class_discord_bot_1_1_c_modify_member_1aee3cda2b5a4b6eddbfe1820d120ac343)`(bool Deaf)` | Deafs a member in a voice channel.
`public inline void `[`SetMute`](#class_discord_bot_1_1_c_modify_member_1a33dd814351e146fc5866f03e1b69acac)`(bool Mute)` | Mutes a member in a voice channel.
`public inline void `[`SetChannel`](#class_discord_bot_1_1_c_modify_member_1ab1ef4fd17b1b0249c202bf505e0c7fe1)`(Channel c)` | Moves a member to a channel.
`public inline std::map< std::string, std::string > `[`GetValues`](#class_discord_bot_1_1_c_modify_member_1a6d78216cf11a090a66970ccecae4baa3)`() const` | 
`public inline bool `[`HasRoles`](#class_discord_bot_1_1_c_modify_member_1af056334208db18e48dee12fe9ccd6e9f)`() const` | 
`public inline  `[`~CModifyMember`](#class_discord_bot_1_1_c_modify_member_1a66b3e886f7b8c225f723e49311573865)`()` | 

## Members

#### `public inline  `[`CModifyMember`](#class_discord_bot_1_1_c_modify_member_1a82b4b753b0b4ec8bca08b3169107279f)`()` 

#### `public inline  `[`CModifyMember`](#class_discord_bot_1_1_c_modify_member_1a40622fec3e1c9f101b78c44019c95c0e)`(User userRef)` 

#### `public inline User `[`GetUserRef`](#class_discord_bot_1_1_c_modify_member_1ab89e63e1e0b5bd46d49b69c212d32de2)`() const` 

#### `public inline void `[`SetUserRef`](#class_discord_bot_1_1_c_modify_member_1a35150e979a36b6cef29e6f38c7d0db95)`(User UserRef)` 

Sets the user to modify.

#### `public inline void `[`SetNick`](#class_discord_bot_1_1_c_modify_member_1a8a74a29d0fa899325e0fdcadb093e413)`(std::string Nick)` 

Sets the new nickname of a user.

> The bot needs following permission `MANAGE_NICKNAMES`

#### `public inline std::vector< Role > `[`GetRoles`](#class_discord_bot_1_1_c_modify_member_1a8619847fc3003899eb54c009f58e784b)`() const` 

#### `public inline void `[`SetRoles`](#class_discord_bot_1_1_c_modify_member_1add5fbef00dda88dd4f0bd7c4f8e71d2b)`(std::vector< Role > Roles)` 

Sets the roles of a user.

> The bot needs following permission `MANAGE_ROLES`

#### `public inline void `[`SetDeaf`](#class_discord_bot_1_1_c_modify_member_1aee3cda2b5a4b6eddbfe1820d120ac343)`(bool Deaf)` 

Deafs a member in a voice channel.

> The bot needs following permission `DEAFEN_MEMBERS`

#### `public inline void `[`SetMute`](#class_discord_bot_1_1_c_modify_member_1a33dd814351e146fc5866f03e1b69acac)`(bool Mute)` 

Mutes a member in a voice channel.

> The bot needs following permission `MUTE_MEMBERS`

#### `public inline void `[`SetChannel`](#class_discord_bot_1_1_c_modify_member_1ab1ef4fd17b1b0249c202bf505e0c7fe1)`(Channel c)` 

Moves a member to a channel.

If c is null the user will be kicked from the voice channel.

> The bot needs following permission `MOVE_MEMBERS`

#### `public inline std::map< std::string, std::string > `[`GetValues`](#class_discord_bot_1_1_c_modify_member_1a6d78216cf11a090a66970ccecae4baa3)`() const` 

#### `public inline bool `[`HasRoles`](#class_discord_bot_1_1_c_modify_member_1af056334208db18e48dee12fe9ccd6e9f)`() const` 

#### `public inline  `[`~CModifyMember`](#class_discord_bot_1_1_c_modify_member_1a66b3e886f7b8c225f723e49311573865)`()` 

# class `DiscordBot::CParty` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_party_1a4edf7f75309f66f881a1a858451c02b4) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< int > > `[`Size`](#class_discord_bot_1_1_c_party_1a6f34b1d6b8de74c768e7a58c7f45678b) | 
`public inline  `[`CParty`](#class_discord_bot_1_1_c_party_1a1ecb25b65ef4091d9cc8bd709faf1826)`()` | 
`public inline  `[`~CParty`](#class_discord_bot_1_1_c_party_1a49ed163734a41623e7d941ae41882439)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_party_1a4edf7f75309f66f881a1a858451c02b4) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< int > > `[`Size`](#class_discord_bot_1_1_c_party_1a6f34b1d6b8de74c768e7a58c7f45678b) 

#### `public inline  `[`CParty`](#class_discord_bot_1_1_c_party_1a1ecb25b65ef4091d9cc8bd709faf1826)`()` 

#### `public inline  `[`~CParty`](#class_discord_bot_1_1_c_party_1a49ed163734a41623e7d941ae41882439)`()` 

# class `DiscordBot::CPermissionOverwrites` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_permission_overwrites_1afe045053cfd5619450ae4ddcb3196235) | User or role id.
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Type`](#class_discord_bot_1_1_c_permission_overwrites_1ae053f933bf00a03bef892329b5b62512) | role or user
`public Permission `[`Allow`](#class_discord_bot_1_1_c_permission_overwrites_1aba356015bcbd86fc544be23fbe7ca08b) | 
`public Permission `[`Deny`](#class_discord_bot_1_1_c_permission_overwrites_1a741c950e4601013eb505412edc297c1d) | 
`public inline  `[`CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ad9d49a0e9b578b14b8297c6b84fa529d)`()` | 
`public inline  `[`~CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ac0da1205cbdc36ed7268e68fc5d4f5e4)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_permission_overwrites_1afe045053cfd5619450ae4ddcb3196235) 

User or role id.

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Type`](#class_discord_bot_1_1_c_permission_overwrites_1ae053f933bf00a03bef892329b5b62512) 

role or user

#### `public Permission `[`Allow`](#class_discord_bot_1_1_c_permission_overwrites_1aba356015bcbd86fc544be23fbe7ca08b) 

#### `public Permission `[`Deny`](#class_discord_bot_1_1_c_permission_overwrites_1a741c950e4601013eb505412edc297c1d) 

#### `public inline  `[`CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ad9d49a0e9b578b14b8297c6b84fa529d)`()` 

#### `public inline  `[`~CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ac0da1205cbdc36ed7268e68fc5d4f5e4)`()` 

# class `DiscordBot::CRole` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_role_1aa85526d9b33531cff2093e289e39ab70) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_role_1a796e1bf95a1453f1ebefe97a51592921) | 
`public std::atomic< uint32_t > `[`Color`](#class_discord_bot_1_1_c_role_1ab17e6da081497e39690816b720af742a) | 
`public std::atomic< bool > `[`Hoist`](#class_discord_bot_1_1_c_role_1a43cc3f6f5a8fbb6bf1bcbbb5b1c593fd) | 
`public std::atomic< int > `[`Position`](#class_discord_bot_1_1_c_role_1a218410586d1a9e71549be1b2dbef093f) | 
`public Permission `[`Permissions`](#class_discord_bot_1_1_c_role_1addc33fd9ff9371c2234d995926c981fa) | 
`public std::atomic< bool > `[`Managed`](#class_discord_bot_1_1_c_role_1aa096db4106187dbc9d8131e6bfec296d) | 
`public std::atomic< bool > `[`Mentionable`](#class_discord_bot_1_1_c_role_1a7c92e2a9947467b28c2331fc242662ae) | 
`public inline  `[`CRole`](#class_discord_bot_1_1_c_role_1ad3a241f605b99182f769f1e0d13f32be)`()` | 
`public inline  `[`~CRole`](#class_discord_bot_1_1_c_role_1a7e99e053200002f3e0dc11e8955c6c4c)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_role_1aa85526d9b33531cff2093e289e39ab70) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Name`](#class_discord_bot_1_1_c_role_1a796e1bf95a1453f1ebefe97a51592921) 

#### `public std::atomic< uint32_t > `[`Color`](#class_discord_bot_1_1_c_role_1ab17e6da081497e39690816b720af742a) 

#### `public std::atomic< bool > `[`Hoist`](#class_discord_bot_1_1_c_role_1a43cc3f6f5a8fbb6bf1bcbbb5b1c593fd) 

#### `public std::atomic< int > `[`Position`](#class_discord_bot_1_1_c_role_1a218410586d1a9e71549be1b2dbef093f) 

#### `public Permission `[`Permissions`](#class_discord_bot_1_1_c_role_1addc33fd9ff9371c2234d995926c981fa) 

#### `public std::atomic< bool > `[`Managed`](#class_discord_bot_1_1_c_role_1aa096db4106187dbc9d8131e6bfec296d) 

#### `public std::atomic< bool > `[`Mentionable`](#class_discord_bot_1_1_c_role_1a7c92e2a9947467b28c2331fc242662ae) 

#### `public inline  `[`CRole`](#class_discord_bot_1_1_c_role_1ad3a241f605b99182f769f1e0d13f32be)`()` 

#### `public inline  `[`~CRole`](#class_discord_bot_1_1_c_role_1a7e99e053200002f3e0dc11e8955c6c4c)`()` 

# class `DiscordBot::CSecrets` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Join`](#class_discord_bot_1_1_c_secrets_1ab1853d5db2cd0935728cddce993864f0) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Spectate`](#class_discord_bot_1_1_c_secrets_1aa1e3503f3ec8cc62452a1d505649842f) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Match`](#class_discord_bot_1_1_c_secrets_1aa731fb6479bfdd693d78639f6d91c59d) | 
`public inline  `[`CSecrets`](#class_discord_bot_1_1_c_secrets_1acac892fa968d5ce8bebd3843e35d985c)`()` | 
`public inline  `[`~CSecrets`](#class_discord_bot_1_1_c_secrets_1afe514bbbbd2232eda8abbf21ea930371)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Join`](#class_discord_bot_1_1_c_secrets_1ab1853d5db2cd0935728cddce993864f0) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Spectate`](#class_discord_bot_1_1_c_secrets_1aa1e3503f3ec8cc62452a1d505649842f) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Match`](#class_discord_bot_1_1_c_secrets_1aa731fb6479bfdd693d78639f6d91c59d) 

#### `public inline  `[`CSecrets`](#class_discord_bot_1_1_c_secrets_1acac892fa968d5ce8bebd3843e35d985c)`()` 

#### `public inline  `[`~CSecrets`](#class_discord_bot_1_1_c_secrets_1afe514bbbbd2232eda8abbf21ea930371)`()` 

# class `DiscordBot::CSongInfo` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`Name`](#class_discord_bot_1_1_c_song_info_1a4ab50f3381ca385501e9a14e9bb0b790) | 
`public std::string `[`Path`](#class_discord_bot_1_1_c_song_info_1a4d3c329eb14587b7892b776db4803d09) | 
`public std::string `[`Duration`](#class_discord_bot_1_1_c_song_info_1a0ae9799c8f2fe49c3961e0905815b455) | 
`public inline  `[`CSongInfo`](#class_discord_bot_1_1_c_song_info_1aeeb154c69ac1221791a723c63010f9c1)`()` | 
`public inline virtual  `[`~CSongInfo`](#class_discord_bot_1_1_c_song_info_1a25ad885220fd5df172eb71b6ee809f9a)`()` | 

## Members

#### `public std::string `[`Name`](#class_discord_bot_1_1_c_song_info_1a4ab50f3381ca385501e9a14e9bb0b790) 

#### `public std::string `[`Path`](#class_discord_bot_1_1_c_song_info_1a4d3c329eb14587b7892b776db4803d09) 

#### `public std::string `[`Duration`](#class_discord_bot_1_1_c_song_info_1a0ae9799c8f2fe49c3961e0905815b455) 

#### `public inline  `[`CSongInfo`](#class_discord_bot_1_1_c_song_info_1aeeb154c69ac1221791a723c63010f9c1)`()` 

#### `public inline virtual  `[`~CSongInfo`](#class_discord_bot_1_1_c_song_info_1a25ad885220fd5df172eb71b6ee809f9a)`()` 

# class `DiscordBot::CUser` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_user_1ad725f7acc947ef792b56dd5d09326609) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Username`](#class_discord_bot_1_1_c_user_1ac2076d6893824b48d75fb50dc10462e0) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Discriminator`](#class_discord_bot_1_1_c_user_1a34f9872abc620a96acaee82662b215fc) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Avatar`](#class_discord_bot_1_1_c_user_1a400bd8ca0bf25b39b2ce4d11a6a1d833) | 
`public std::atomic< bool > `[`Bot`](#class_discord_bot_1_1_c_user_1a0b72ae9c3200f11427d085ab6d8a8b50) | 
`public std::atomic< bool > `[`System`](#class_discord_bot_1_1_c_user_1ade1163c4b90d4cd8a27f4f2fa61efe67) | 
`public std::atomic< bool > `[`MFAEnabled`](#class_discord_bot_1_1_c_user_1af0f54043e1ca1dce3d49a18ac6cf8d7f) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Locale`](#class_discord_bot_1_1_c_user_1a3d12773268af926b7ed05eae05c34041) | 
`public std::atomic< bool > `[`Verified`](#class_discord_bot_1_1_c_user_1ad85fd7f4495518984b9df01f7f5e67a4) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Email`](#class_discord_bot_1_1_c_user_1af7e9dea1e26a813f6dafa381e728a95b) | 
`public UserFlags `[`Flags`](#class_discord_bot_1_1_c_user_1a7b984248ace5c45ddc234b48193f1c54) | 
`public PremiumTypes `[`PremiumType`](#class_discord_bot_1_1_c_user_1a8ec5a1e09a2af5464d63dbca27768141) | 
`public UserFlags `[`PublicFlags`](#class_discord_bot_1_1_c_user_1ad7ae7b4b87416dfa408c1bc9ec008981) | 
`public Activity `[`Game`](#class_discord_bot_1_1_c_user_1adda165d06ca055c9a2992beab9d016dd) | 
`public OnlineState `[`State`](#class_discord_bot_1_1_c_user_1a4c135c96d1f84f60feda06da57180433) | 
`public OnlineState `[`Desktop`](#class_discord_bot_1_1_c_user_1a4c312a1772ff982708145058180dcdd2) | 
`public OnlineState `[`Mobile`](#class_discord_bot_1_1_c_user_1ae50b239438dd87f97d5b9d9d0e06db9a) | 
`public OnlineState `[`Web`](#class_discord_bot_1_1_c_user_1aa38b340c2d2b12b356f61dd21729ed7b) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< Activity > > `[`Activities`](#class_discord_bot_1_1_c_user_1a4ea71867d361b3ec2851007aa52a4de2) | 
`public inline  `[`CUser`](#class_discord_bot_1_1_c_user_1a43eb10cf753d91feb8088424cc063a62)`()` | 
`public inline  `[`~CUser`](#class_discord_bot_1_1_c_user_1abe219ea84f96bb36e5e3106f8427c25f)`()` | 

## Members

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`ID`](#class_discord_bot_1_1_c_user_1ad725f7acc947ef792b56dd5d09326609) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Username`](#class_discord_bot_1_1_c_user_1ac2076d6893824b48d75fb50dc10462e0) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Discriminator`](#class_discord_bot_1_1_c_user_1a34f9872abc620a96acaee82662b215fc) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Avatar`](#class_discord_bot_1_1_c_user_1a400bd8ca0bf25b39b2ce4d11a6a1d833) 

#### `public std::atomic< bool > `[`Bot`](#class_discord_bot_1_1_c_user_1a0b72ae9c3200f11427d085ab6d8a8b50) 

#### `public std::atomic< bool > `[`System`](#class_discord_bot_1_1_c_user_1ade1163c4b90d4cd8a27f4f2fa61efe67) 

#### `public std::atomic< bool > `[`MFAEnabled`](#class_discord_bot_1_1_c_user_1af0f54043e1ca1dce3d49a18ac6cf8d7f) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Locale`](#class_discord_bot_1_1_c_user_1a3d12773268af926b7ed05eae05c34041) 

#### `public std::atomic< bool > `[`Verified`](#class_discord_bot_1_1_c_user_1ad85fd7f4495518984b9df01f7f5e67a4) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`Email`](#class_discord_bot_1_1_c_user_1af7e9dea1e26a813f6dafa381e728a95b) 

#### `public UserFlags `[`Flags`](#class_discord_bot_1_1_c_user_1a7b984248ace5c45ddc234b48193f1c54) 

#### `public PremiumTypes `[`PremiumType`](#class_discord_bot_1_1_c_user_1a8ec5a1e09a2af5464d63dbca27768141) 

#### `public UserFlags `[`PublicFlags`](#class_discord_bot_1_1_c_user_1ad7ae7b4b87416dfa408c1bc9ec008981) 

#### `public Activity `[`Game`](#class_discord_bot_1_1_c_user_1adda165d06ca055c9a2992beab9d016dd) 

#### `public OnlineState `[`State`](#class_discord_bot_1_1_c_user_1a4c135c96d1f84f60feda06da57180433) 

#### `public OnlineState `[`Desktop`](#class_discord_bot_1_1_c_user_1a4c312a1772ff982708145058180dcdd2) 

#### `public OnlineState `[`Mobile`](#class_discord_bot_1_1_c_user_1ae50b239438dd87f97d5b9d9d0e06db9a) 

#### `public OnlineState `[`Web`](#class_discord_bot_1_1_c_user_1aa38b340c2d2b12b356f61dd21729ed7b) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::vector< Activity > > `[`Activities`](#class_discord_bot_1_1_c_user_1a4ea71867d361b3ec2851007aa52a4de2) 

#### `public inline  `[`CUser`](#class_discord_bot_1_1_c_user_1a43eb10cf753d91feb8088424cc063a62)`()` 

#### `public inline  `[`~CUser`](#class_discord_bot_1_1_c_user_1abe219ea84f96bb36e5e3106f8427c25f)`()` 

# class `DiscordBot::CVoiceState` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Guild `[`GuildRef`](#class_discord_bot_1_1_c_voice_state_1a9c5365fcc6ed2138559490ebca83b361) | 
`public Channel `[`ChannelRef`](#class_discord_bot_1_1_c_voice_state_1a226f21040d7df272bfc4305a963479c2) | 
`public User `[`UserRef`](#class_discord_bot_1_1_c_voice_state_1a32809ad2a9d9a2bbc222b501f35a031e) | 
`public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`SessionID`](#class_discord_bot_1_1_c_voice_state_1ac544d10684a5fe822b0a64e052ed7ef1) | 
`public std::atomic< bool > `[`Deaf`](#class_discord_bot_1_1_c_voice_state_1a028a288598732454a070937c628a081b) | 
`public std::atomic< bool > `[`Mute`](#class_discord_bot_1_1_c_voice_state_1afbb5781bd301784fd34ddff1519bb808) | 
`public std::atomic< bool > `[`SelfDeaf`](#class_discord_bot_1_1_c_voice_state_1a1b050f2968554f2cb80b5778ee0ac355) | 
`public std::atomic< bool > `[`SelfMute`](#class_discord_bot_1_1_c_voice_state_1a4c46a643505a57b4486f34833a8d241c) | 
`public std::atomic< bool > `[`SelfStream`](#class_discord_bot_1_1_c_voice_state_1a4e5e02c5e0cb080279f921c6dac92530) | 
`public std::atomic< bool > `[`Supress`](#class_discord_bot_1_1_c_voice_state_1a9d19cb0a2cc35f5e5429213f03574b60) | 
`public inline  `[`CVoiceState`](#class_discord_bot_1_1_c_voice_state_1a72add1f4bf4f9e4155eec27c2b54ff1b)`()` | 
`public inline  `[`~CVoiceState`](#class_discord_bot_1_1_c_voice_state_1afbd50af849359a9137e452b70901cb73)`()` | 

## Members

#### `public Guild `[`GuildRef`](#class_discord_bot_1_1_c_voice_state_1a9c5365fcc6ed2138559490ebca83b361) 

#### `public Channel `[`ChannelRef`](#class_discord_bot_1_1_c_voice_state_1a226f21040d7df272bfc4305a963479c2) 

#### `public User `[`UserRef`](#class_discord_bot_1_1_c_voice_state_1a32809ad2a9d9a2bbc222b501f35a031e) 

#### `public `[`atomic`](#class_discord_bot_1_1atomic)`< std::string > `[`SessionID`](#class_discord_bot_1_1_c_voice_state_1ac544d10684a5fe822b0a64e052ed7ef1) 

#### `public std::atomic< bool > `[`Deaf`](#class_discord_bot_1_1_c_voice_state_1a028a288598732454a070937c628a081b) 

#### `public std::atomic< bool > `[`Mute`](#class_discord_bot_1_1_c_voice_state_1afbb5781bd301784fd34ddff1519bb808) 

#### `public std::atomic< bool > `[`SelfDeaf`](#class_discord_bot_1_1_c_voice_state_1a1b050f2968554f2cb80b5778ee0ac355) 

#### `public std::atomic< bool > `[`SelfMute`](#class_discord_bot_1_1_c_voice_state_1a4c46a643505a57b4486f34833a8d241c) 

#### `public std::atomic< bool > `[`SelfStream`](#class_discord_bot_1_1_c_voice_state_1a4e5e02c5e0cb080279f921c6dac92530) 

#### `public std::atomic< bool > `[`Supress`](#class_discord_bot_1_1_c_voice_state_1a9d19cb0a2cc35f5e5429213f03574b60) 

#### `public inline  `[`CVoiceState`](#class_discord_bot_1_1_c_voice_state_1a72add1f4bf4f9e4155eec27c2b54ff1b)`()` 

#### `public inline  `[`~CVoiceState`](#class_discord_bot_1_1_c_voice_state_1afbd50af849359a9137e452b70901cb73)`()` 

# class `DiscordBot::IAction` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IAction`](#class_discord_bot_1_1_i_action_1a9d29a22fff202ab50495970dc3d01c88)`(ActionType Type)` | 
`public inline ActionType `[`GetTypes`](#class_discord_bot_1_1_i_action_1a8c4b9cb5b255fcb95fcc31bba7209833)`() const` | 
`public virtual  `[`~IAction`](#class_discord_bot_1_1_i_action_1ab431fb3fc6e528f9dc8ce2d7a980365d)`() = default` | 

## Members

#### `public inline  `[`IAction`](#class_discord_bot_1_1_i_action_1a9d29a22fff202ab50495970dc3d01c88)`(ActionType Type)` 

#### `public inline ActionType `[`GetTypes`](#class_discord_bot_1_1_i_action_1a8c4b9cb5b255fcb95fcc31bba7209833)`() const` 

#### `public virtual  `[`~IAction`](#class_discord_bot_1_1_i_action_1ab431fb3fc6e528f9dc8ce2d7a980365d)`() = default` 

# class `DiscordBot::IAudioSource` 

Interface for voice connections.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a7f978062ea568cacd1d7f5472a0eb06c)`()` | 
`public uint32_t `[`OnRead`](#class_discord_bot_1_1_i_audio_source_1aa7ae436ff71e9fda2565bc890d025695)`(uint16_t * Buf,uint32_t Samples)` | Called if more audio data is needed.
`public inline  `[`~IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a8097fb79fcbf074d78da475261db54d5)`()` | 

## Members

#### `public inline  `[`IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a7f978062ea568cacd1d7f5472a0eb06c)`()` 

#### `public uint32_t `[`OnRead`](#class_discord_bot_1_1_i_audio_source_1aa7ae436ff71e9fda2565bc890d025695)`(uint16_t * Buf,uint32_t Samples)` 

Called if more audio data is needed.

#### Parameters
* `Buf` Buffer to fill. 

* `Samples` Samples per channel. The complete buffer size if Samples * Channelcount. The channel count used by this library is 2.

The audio samplerate must 48000 Hz and stereo.

#### Returns
Must return the filled samples. If the return value is smaller than the Samples parameter, the playback is stopped after sending.

#### `public inline  `[`~IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a8097fb79fcbf074d78da475261db54d5)`()` 

# class `DiscordBot::ICommand` 

Interface to handle commands.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`ICommand`](#class_discord_bot_1_1_i_command_1ab194da594d22a02612dfe4cb56c32e9f)`() = default` | 
`public void `[`OnExecute`](#class_discord_bot_1_1_i_command_1a217e8f34caf31e2ca3877903b87d0915)`(CommandContext Context)` | Called by the controller if a command with is associated with this instance, is called.
`public virtual  `[`~ICommand`](#class_discord_bot_1_1_i_command_1a11307ced4250c78249e788d48deb790c)`() = default` | 
`protected void `[`RegisterCommandHandler`](#class_discord_bot_1_1_i_command_1ad1680c51ba532da704fd0b37d3fd8763)`(const std::string & Cmd,OnExecuteCommand call)` | Registers a new command handler function.
`typedef `[`OnExecuteCommand`](#class_discord_bot_1_1_i_command_1a18473ed2cf60dcd77cf85375d7fe8ce1) | 

## Members

#### `public  `[`ICommand`](#class_discord_bot_1_1_i_command_1ab194da594d22a02612dfe4cb56c32e9f)`() = default` 

#### `public void `[`OnExecute`](#class_discord_bot_1_1_i_command_1a217e8f34caf31e2ca3877903b87d0915)`(CommandContext Context)` 

Called by the controller if a command with is associated with this instance, is called.

#### `public virtual  `[`~ICommand`](#class_discord_bot_1_1_i_command_1a11307ced4250c78249e788d48deb790c)`() = default` 

#### `protected void `[`RegisterCommandHandler`](#class_discord_bot_1_1_i_command_1ad1680c51ba532da704fd0b37d3fd8763)`(const std::string & Cmd,OnExecuteCommand call)` 

Registers a new command handler function.

#### Parameters
* `cmd` Command name. 

* `call` Method to call.

#### `typedef `[`OnExecuteCommand`](#class_discord_bot_1_1_i_command_1a18473ed2cf60dcd77cf85375d7fe8ce1) 

# class `DiscordBot::ICommandsConfig` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a01435626b2e5a3cf719883e68ad0d52a)`()` | 
`public void `[`AddRoles`](#class_discord_bot_1_1_i_commands_config_1a79bb8f6b899d2b5b5ed68f60c2140ad3)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` | Adds roles to a given command for a given server.
`public std::vector< std::string > `[`GetRoles`](#class_discord_bot_1_1_i_commands_config_1a26d901aeb0cd2085d83aad5b26a71b23)`(const std::string & Guild,const std::string & Command)` | #### Returns
`public void `[`DeleteCommand`](#class_discord_bot_1_1_i_commands_config_1a68eaaee98f255a3dd8227e11a849a0d0)`(const std::string & Guild,const std::string & Command)` | Deletes the config for a given command on a given server.
`public void `[`RemoveRoles`](#class_discord_bot_1_1_i_commands_config_1a51861e9a49b8da171143dd84a2728b7d)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` | Removes given roles of a command.
`public void `[`ChangePrefix`](#class_discord_bot_1_1_i_commands_config_1a9ddb746dff31d6da7586657dbd1b1943)`(const std::string & Guild,const std::string & Prefix)` | Changes the prefix for a given guild.
`public void `[`RemovePrefix`](#class_discord_bot_1_1_i_commands_config_1a9879c696e562be4988ae97e84a4f24f3)`(const std::string & Guild)` | Removes a prefix from a guild.
`public std::string `[`GetPrefix`](#class_discord_bot_1_1_i_commands_config_1a94d08d6197799b675fc8782353a2b4a5)`(const std::string & Guild,const std::string & Default)` | #### Returns
`public inline virtual  `[`~ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a4a74d3e3a5c78d88041ffb7e626460fc)`()` | 

## Members

#### `public inline  `[`ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a01435626b2e5a3cf719883e68ad0d52a)`()` 

#### `public void `[`AddRoles`](#class_discord_bot_1_1_i_commands_config_1a79bb8f6b899d2b5b5ed68f60c2140ad3)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` 

Adds roles to a given command for a given server.

#### Parameters
* `Guild` Server to save the config for. 

* `Command` Command name. e.g. 'h' 

* `Roles` List of roles to apply to the command. Only users with these roles can access the command.

#### `public std::vector< std::string > `[`GetRoles`](#class_discord_bot_1_1_i_commands_config_1a26d901aeb0cd2085d83aad5b26a71b23)`(const std::string & Guild,const std::string & Command)` 

#### Returns
Returns a list of a command for a given guild.

#### `public void `[`DeleteCommand`](#class_discord_bot_1_1_i_commands_config_1a68eaaee98f255a3dd8227e11a849a0d0)`(const std::string & Guild,const std::string & Command)` 

Deletes the config for a given command on a given server.

#### `public void `[`RemoveRoles`](#class_discord_bot_1_1_i_commands_config_1a51861e9a49b8da171143dd84a2728b7d)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` 

Removes given roles of a command.

#### `public void `[`ChangePrefix`](#class_discord_bot_1_1_i_commands_config_1a9ddb746dff31d6da7586657dbd1b1943)`(const std::string & Guild,const std::string & Prefix)` 

Changes the prefix for a given guild.

#### `public void `[`RemovePrefix`](#class_discord_bot_1_1_i_commands_config_1a9879c696e562be4988ae97e84a4f24f3)`(const std::string & Guild)` 

Removes a prefix from a guild.

#### `public std::string `[`GetPrefix`](#class_discord_bot_1_1_i_commands_config_1a94d08d6197799b675fc8782353a2b4a5)`(const std::string & Guild,const std::string & Default)` 

#### Returns
Returns the guild prefix or the default prefix.

#### `public inline virtual  `[`~ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a4a74d3e3a5c78d88041ffb7e626460fc)`()` 

# class `DiscordBot::IController` 

Controller interface which receives events from the client.

All callbacks can called from different threads.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`IController`](#class_discord_bot_1_1_i_controller_1a2638ae1c94de5c42e51e0543a8855a12)`(`[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client)` * client)` | 
`public inline virtual void `[`OnReady`](#class_discord_bot_1_1_i_controller_1a3bd7ab597aa0d5df8d178b30664a30a3)`()` | Called if the handshake with discord is finished.
`public inline virtual void `[`OnVoiceStateUpdate`](#class_discord_bot_1_1_i_controller_1ae66eb3a255a5c34d0f4399fa02038332)`(Guild guild,GuildMember Member)` | Called if the voice state of a guild member updates. Eg. move, connect, disconnect.
`public inline virtual void `[`OnMemberAdd`](#class_discord_bot_1_1_i_controller_1ab870981365c87f89d7206c205adef34e)`(Guild guild,GuildMember Member)` | Called if a guild member joins.
`public inline virtual void `[`OnMemberUpdate`](#class_discord_bot_1_1_i_controller_1a7041d80ea33596de1d2dfc05bd9adac9)`(Guild guild,GuildMember Member)` | Called if a guild member updates. E.g. Nick, premium support, roles.
`public inline virtual void `[`OnMemberRemove`](#class_discord_bot_1_1_i_controller_1a7a5cf836e3fd2f2c1cd4d0e206e12a9b)`(Guild guild,GuildMember Member)` | Called if a guild member leaves a guild. E.g. Ban, kick, leave.
`public inline virtual void `[`OnPresenceUpdate`](#class_discord_bot_1_1_i_controller_1a38b621dd0e8a22d9765ed15667771f94)`(Guild guild,GuildMember Member)` | Called if a user changes his activity state or online state.
`public void `[`OnMessage`](#class_discord_bot_1_1_i_controller_1a3c2ec985bfcf6944485e7944f321ab79)`(Message msg)` | Called if a new message was sended. Process the message and call associated commands.
`public inline virtual void `[`OnMessageEdited`](#class_discord_bot_1_1_i_controller_1a0f5f690554ab9fa0462fd9c8ffef8288)`(Message msg)` | Called if a message is updated.
`public inline virtual void `[`OnMessageDeleted`](#class_discord_bot_1_1_i_controller_1ac08285b45f4aa24566bb8cb7c13076a8)`(Message msg)` | Called if a message is deleted.
`public inline virtual void `[`OnGuildAvailable`](#class_discord_bot_1_1_i_controller_1adbb17bf6c4af2c17f8ae67a110192084)`(Guild guild)` | Called if a guild becomes available, either after OnReady or if a guild becomes available again.
`public inline virtual void `[`OnGuildJoin`](#class_discord_bot_1_1_i_controller_1a845a6f4daf027b315c3f81a12ab78b37)`(Guild guild)` | Called if the bot joins a new guild.
`public inline virtual void `[`OnGuildUnavailable`](#class_discord_bot_1_1_i_controller_1a6e523dc563fa137548a5275b9803c5aa)`(Guild guild)` | Called if a guild becomes unavailable.
`public inline virtual void `[`OnGuildLeave`](#class_discord_bot_1_1_i_controller_1a42b1c7dc591ae7dae11f2b3875c0ff30)`(Guild guild)` | Called if the bot leaves a guild.
`public inline virtual void `[`OnEndSpeaking`](#class_discord_bot_1_1_i_controller_1ab1898d266f6355a43d9aa6026ca0ec18)`(Guild guild)` | Called if a audio source finished playing.
`public inline virtual void `[`OnResume`](#class_discord_bot_1_1_i_controller_1adceb55f3e9f22da4a5e9446652e5ade8)`()` | Called if the client resumes the session with discord.
`public inline virtual void `[`OnDisconnect`](#class_discord_bot_1_1_i_controller_1a9fc8cbcc94f3a5b2e7c8073b2df71eb1)`()` | Called if the bot lose the connection to discord or when the bot quits.
`public inline virtual void `[`OnQuit`](#class_discord_bot_1_1_i_controller_1a1fcb192e22635e661f2a0b43ccef57cc)`()` | Called if.
`public inline std::string `[`GetPrefix`](#class_discord_bot_1_1_i_controller_1a92ba0515eb09f7b414861edddbc87298)`()` | #### Returns
`public std::string `[`GetPrefix`](#class_discord_bot_1_1_i_controller_1a33ed32b4980dc8a438e0e4648d2ce8fd)`(Guild g)` | #### Returns
`public inline CommandsConfig `[`GetCmdConfig`](#class_discord_bot_1_1_i_controller_1aad54dd7cc25e3ee9a92b0fafee55a076)`()` | #### Returns
`public inline bool `[`CommandExists`](#class_discord_bot_1_1_i_controller_1afd8fd9073c63d193969a737387e9cf12)`(const std::string & Cmd)` | 
`public inline AccessMode `[`GetAccessMode`](#class_discord_bot_1_1_i_controller_1a03e3d3cd7ab941ebf880bc1c2fb5bc22)`(const std::string & Cmd)` | 
`public std::vector< `[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` > `[`GetCommands`](#class_discord_bot_1_1_i_controller_1aef6d9735bd82ba3c012a225195663ef9)`(Guild guild,GuildMember member)` | #### Returns
`public virtual  `[`~IController`](#class_discord_bot_1_1_i_controller_1a38826f2f536f6d9f9612d3b923ad6cfc)`() = default` | 
`protected `[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client)` * `[`Client`](#class_discord_bot_1_1_i_controller_1aa9ba92b3d7e99b9c233bd5f1e7cb190f) | 
`protected std::string `[`Prefix`](#class_discord_bot_1_1_i_controller_1a54494f20ea740359fe5cb12a72096d5b) | Default command prefix.
`protected CommandsConfig `[`CmdsConfig`](#class_discord_bot_1_1_i_controller_1adce3077b1680dc46caa24cbfc3811819) | Member to save and load the config for the different commands.
`protected template<>`  <br/>`inline void `[`RegisterCommand`](#class_discord_bot_1_1_i_controller_1a7997587f2ee921c49c0325dea2ce7433)`(`[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` Desc,Args ... args)` | 
`protected inline virtual void `[`OnMessage`](#class_discord_bot_1_1_i_controller_1a8ced2c48863dc1be897b389a80e9bd67)`(Message msg,bool & Handled)` | Called if a new message was sended.

## Members

#### `public  `[`IController`](#class_discord_bot_1_1_i_controller_1a2638ae1c94de5c42e51e0543a8855a12)`(`[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client)` * client)` 

#### `public inline virtual void `[`OnReady`](#class_discord_bot_1_1_i_controller_1a3bd7ab597aa0d5df8d178b30664a30a3)`()` 

Called if the handshake with discord is finished.

#### `public inline virtual void `[`OnVoiceStateUpdate`](#class_discord_bot_1_1_i_controller_1ae66eb3a255a5c34d0f4399fa02038332)`(Guild guild,GuildMember Member)` 

Called if the voice state of a guild member updates. Eg. move, connect, disconnect.

#### Parameters
* `guild` Guild which contains the member 

* `Member` Member which voice states has been updated.

The GUILD_VOICE_STATES intent needs to be set to receive this event. This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMemberAdd`](#class_discord_bot_1_1_i_controller_1ab870981365c87f89d7206c205adef34e)`(Guild guild,GuildMember Member)` 

Called if a guild member joins.

#### Parameters
* `guild` Guild which contains the member 

* `Member` Member which has been join.

The GUILD_MEMBERS intent needs to be set to receive this event. Also you must activate "Server Members Intent" under the bot section of your Discord Application (Website).This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMemberUpdate`](#class_discord_bot_1_1_i_controller_1a7041d80ea33596de1d2dfc05bd9adac9)`(Guild guild,GuildMember Member)` 

Called if a guild member updates. E.g. Nick, premium support, roles.

#### Parameters
* `guild` Guild which contains the member 

* `Member` Member which has been updated.

The GUILD_MEMBERS intent needs to be set to receive this event. Also you must activate "Server Members Intent" under the bot section of your Discord Application (Website).This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMemberRemove`](#class_discord_bot_1_1_i_controller_1a7a5cf836e3fd2f2c1cd4d0e206e12a9b)`(Guild guild,GuildMember Member)` 

Called if a guild member leaves a guild. E.g. Ban, kick, leave.

#### Parameters
* `guild` Guild which had contains the member 

* `Member` Member which leaves

The GUILD_MEMBERS Also you must activate "Server Members Intent" under the bot section of your Discord Application (Website).This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnPresenceUpdate`](#class_discord_bot_1_1_i_controller_1a38b621dd0e8a22d9765ed15667771f94)`(Guild guild,GuildMember Member)` 

Called if a user changes his activity state or online state.

#### Parameters
* `guild` Guild which had contains the member 

* `Member` Member which updates

The GUILD_PRESENCES intent needs to be set to receive this event. Please visit [this](https://discord.com/developers/docs/topics/gateway#privileged-intents) website to use this intent.

#### `public void `[`OnMessage`](#class_discord_bot_1_1_i_controller_1a3c2ec985bfcf6944485e7944f321ab79)`(Message msg)` 

Called if a new message was sended. Process the message and call associated commands.

Integrated help command "Prefix h" or "Prefix help".

#### Parameters
* `msg` Message object. 

**See also**: [CMessage](#class_discord_bot_1_1_c_message) for more informations.

The GUILD_MESSAGES intent needs to be set to receive this event. This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMessageEdited`](#class_discord_bot_1_1_i_controller_1a0f5f690554ab9fa0462fd9c8ffef8288)`(Message msg)` 

Called if a message is updated.

#### Parameters
* `msg` Message object which contains the update data.

The GUILD_MESSAGES intent needs to be set to receive this event. This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMessageDeleted`](#class_discord_bot_1_1_i_controller_1ac08285b45f4aa24566bb8cb7c13076a8)`(Message msg)` 

Called if a message is deleted.

#### Parameters
* `msg` Partial message object which contains the message id, guild and channel.

The GUILD_MESSAGES intent needs to be set to receive this event. This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnGuildAvailable`](#class_discord_bot_1_1_i_controller_1adbb17bf6c4af2c17f8ae67a110192084)`(Guild guild)` 

Called if a guild becomes available, either after OnReady or if a guild becomes available again.

#### Parameters
* `guild` Guild which comes available.

#### `public inline virtual void `[`OnGuildJoin`](#class_discord_bot_1_1_i_controller_1a845a6f4daf027b315c3f81a12ab78b37)`(Guild guild)` 

Called if the bot joins a new guild.

#### Parameters
* `guild` The joined guild.

#### `public inline virtual void `[`OnGuildUnavailable`](#class_discord_bot_1_1_i_controller_1a6e523dc563fa137548a5275b9803c5aa)`(Guild guild)` 

Called if a guild becomes unavailable.

#### Parameters
* `guild` Guild which comes unavailable.

#### `public inline virtual void `[`OnGuildLeave`](#class_discord_bot_1_1_i_controller_1a42b1c7dc591ae7dae11f2b3875c0ff30)`(Guild guild)` 

Called if the bot leaves a guild.

#### Parameters
* `guild` The leaved guild.

#### `public inline virtual void `[`OnEndSpeaking`](#class_discord_bot_1_1_i_controller_1ab1898d266f6355a43d9aa6026ca0ec18)`(Guild guild)` 

Called if a audio source finished playing.

#### Parameters
* `guild` Guild where the audio source finished.

#### `public inline virtual void `[`OnResume`](#class_discord_bot_1_1_i_controller_1adceb55f3e9f22da4a5e9446652e5ade8)`()` 

Called if the client resumes the session with discord.

#### `public inline virtual void `[`OnDisconnect`](#class_discord_bot_1_1_i_controller_1a9fc8cbcc94f3a5b2e7c8073b2df71eb1)`()` 

Called if the bot lose the connection to discord or when the bot quits.

#### `public inline virtual void `[`OnQuit`](#class_discord_bot_1_1_i_controller_1a1fcb192e22635e661f2a0b43ccef57cc)`()` 

Called if.

**See also**: [IDiscordClient::Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) is called.

In some situations the Quit() method is called internally from the client. This occurs if there is a huge error.

#### `public inline std::string `[`GetPrefix`](#class_discord_bot_1_1_i_controller_1a92ba0515eb09f7b414861edddbc87298)`()` 

#### Returns
Gets the command prefix.

#### `public std::string `[`GetPrefix`](#class_discord_bot_1_1_i_controller_1a33ed32b4980dc8a438e0e4648d2ce8fd)`(Guild g)` 

#### Returns
Gets the prefix for a given guild or the default prefix, if no ones is configured.

#### `public inline CommandsConfig `[`GetCmdConfig`](#class_discord_bot_1_1_i_controller_1aad54dd7cc25e3ee9a92b0fafee55a076)`()` 

#### Returns
Gets the commands config.

#### `public inline bool `[`CommandExists`](#class_discord_bot_1_1_i_controller_1afd8fd9073c63d193969a737387e9cf12)`(const std::string & Cmd)` 

#### `public inline AccessMode `[`GetAccessMode`](#class_discord_bot_1_1_i_controller_1a03e3d3cd7ab941ebf880bc1c2fb5bc22)`(const std::string & Cmd)` 

#### `public std::vector< `[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` > `[`GetCommands`](#class_discord_bot_1_1_i_controller_1aef6d9735bd82ba3c012a225195663ef9)`(Guild guild,GuildMember member)` 

#### Returns
Gets all commands for a member. Only commands which the member can execute will be return.

#### `public virtual  `[`~IController`](#class_discord_bot_1_1_i_controller_1a38826f2f536f6d9f9612d3b923ad6cfc)`() = default` 

#### `protected `[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client)` * `[`Client`](#class_discord_bot_1_1_i_controller_1aa9ba92b3d7e99b9c233bd5f1e7cb190f) 

#### `protected std::string `[`Prefix`](#class_discord_bot_1_1_i_controller_1a54494f20ea740359fe5cb12a72096d5b) 

Default command prefix.

#### `protected CommandsConfig `[`CmdsConfig`](#class_discord_bot_1_1_i_controller_1adce3077b1680dc46caa24cbfc3811819) 

Member to save and load the config for the different commands.

**See also**: [ICommandsConfig](#class_discord_bot_1_1_i_commands_config) for more informations

#### `protected template<>`  <br/>`inline void `[`RegisterCommand`](#class_discord_bot_1_1_i_controller_1a7997587f2ee921c49c0325dea2ce7433)`(`[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` Desc,Args ... args)` 

#### `protected inline virtual void `[`OnMessage`](#class_discord_bot_1_1_i_controller_1a8ced2c48863dc1be897b389a80e9bd67)`(Message msg,bool & Handled)` 

Called if a new message was sended.

#### Parameters
* `msg` Message object. 

**See also**: [CMessage](#class_discord_bot_1_1_c_message) for more informations. 

#### Parameters
* `Handled` Set to true if no command which is associated with the message should called.

# class `DiscordBot::IDiscordClient` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client_1af4dcaa48b418a83ff2a50c61750b676a)`()` | 
`public template<>`  <br/>`inline void `[`RegisterController`](#class_discord_bot_1_1_i_discord_client_1a040cc1da9bae74fcd74cab86edcd2fc2)`(Args &&... args)` | Registers a controller for this client. This controller receives all events of the client.
`public template<>`  <br/>`inline void `[`RegisterMusicQueue`](#class_discord_bot_1_1_i_discord_client_1abd3b3e9d68d83e2d4fa7033e877b4626)`(Args &&... args)` | Registers a music queue template for this client. This queue type will created for each connected voice server and handles the audio.
`public inline Controller `[`GetCurrentController`](#class_discord_bot_1_1_i_discord_client_1aed9c1f3ebbf00027c652bbbd5f1f2d5a)`()` | #### Returns
`public void `[`SetState`](#class_discord_bot_1_1_i_discord_client_1a81aa26592690c7952c2b4f2d2258b6bd)`(OnlineState state)` | Sets the online status of the bot.
`public void `[`SetAFK`](#class_discord_bot_1_1_i_discord_client_1a69a03ac581d00b014e990f0278ca6362)`(bool AFK)` | Sets the bot AFK.
`public void `[`SetActivity`](#class_discord_bot_1_1_i_discord_client_1a68402cb9321f06e728e5d8f260ce8c51)`(const std::string & Text,const std::string & URL)` | Sets the "Playing" status text or sets the bot in streaming mode.
`public void `[`AddToQueue`](#class_discord_bot_1_1_i_discord_client_1a9a9277a4ce79e8e8b618a3d30f8aa1ef)`(Guild guild,SongInfo Info)` | Adds a song to the music queue.
`public bool `[`StartSpeaking`](#class_discord_bot_1_1_i_discord_client_1a82c7f5b7a509e4fa039fa3629e92ee74)`(Channel channel)` | Connects to the given channel and uses the queue to speak.
`public bool `[`StartSpeaking`](#class_discord_bot_1_1_i_discord_client_1a6e06f669fdb311c7f749867e1e141f8c)`(Channel channel,AudioSource source)` | Connects to the given channel and uses the source to speak.
`public void `[`PauseSpeaking`](#class_discord_bot_1_1_i_discord_client_1a0534158e6645b013430306740d33f820)`(Guild guild)` | Pauses the audio source.
`public void `[`ResumeSpeaking`](#class_discord_bot_1_1_i_discord_client_1ae7a5041c334af8a002a7cf74c0cd9d30)`(Guild guild)` | Resumes the audio source.
`public void `[`StopSpeaking`](#class_discord_bot_1_1_i_discord_client_1ad116e7f0ea9d26dbbddc5d8734a5aa56)`(Guild guild)` | Stops the audio source.
`public void `[`RemoveSong`](#class_discord_bot_1_1_i_discord_client_1aa6baeb4247fc587157fc63d818d5d154)`(Channel channel,size_t Index)` | Removes a song from the queue by its index.
`public void `[`RemoveSong`](#class_discord_bot_1_1_i_discord_client_1a984b99648d9efee75c546ecdd02bb7e5)`(Channel channel,const std::string & Name)` | Removes a song from the queue by its title or part of the title.
`public void `[`Join`](#class_discord_bot_1_1_i_discord_client_1a7c94dca38b8e6a85c55e197facf5d90b)`(Channel channel)` | Joins a audio channel.
`public void `[`Leave`](#class_discord_bot_1_1_i_discord_client_1a804386469586ccf5f07ecbe2081e6d10)`(Guild guild)` | Leaves the audio channel.
`public void `[`SendMessage`](#class_discord_bot_1_1_i_discord_client_1adf448d2431aa2bd81231a84f76783f39)`(Channel channel,const std::string Text,Embed embed,bool TTS)` | Sends a message to a given channel.
`public void `[`SendMessage`](#class_discord_bot_1_1_i_discord_client_1a72e0ad357e433f61891099cced3d5feb)`(User user,const std::string Text,Embed embed,bool TTS)` | Sends a message to a given user.
`public AudioSource `[`GetAudioSource`](#class_discord_bot_1_1_i_discord_client_1af8b9bc5e74a41864df1f0097b156fd56)`(Guild guild)` | #### Returns
`public MusicQueue `[`GetMusicQueue`](#class_discord_bot_1_1_i_discord_client_1ae793b7f726404d4847fb1e2175afea29)`(Guild guild)` | #### Returns
`public bool `[`IsPlaying`](#class_discord_bot_1_1_i_discord_client_1a959ba88e7bd473b5215aaaa8fa5f3810)`(Guild guild)` | #### Returns
`public void `[`Run`](#class_discord_bot_1_1_i_discord_client_1a691afe8d9b78ddc0fd0ab6dab7fa84b3)`()` | Runs the bot. The call returns if you calls [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955).
`public void `[`Quit`](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955)`()` | Quits the bot. And disconnects all voice states.
`public void `[`QuitAsync`](#class_discord_bot_1_1_i_discord_client_1af5aa50318eedb240da472fa49d02fe0c)`()` | Same as [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) but as asynchronous call. Internally [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) is called.
`public User `[`GetBotUser`](#class_discord_bot_1_1_i_discord_client_1a67ffca8f161f8959646a678aa3e228eb)`()` | #### Returns
`public GuildMember `[`GetBotMember`](#class_discord_bot_1_1_i_discord_client_1abdcf0cad256306e73c774b3b7c5f775c)`(Guild guild)` | #### Returns
`public Guilds `[`GetGuilds`](#class_discord_bot_1_1_i_discord_client_1af2e18f5e98535ac93a5c7b6aa8ccb1af)`()` | #### Returns
`public Guild `[`GetGuild`](#class_discord_bot_1_1_i_discord_client_1a89d6129fe0b958359c3694d83a463ef5)`(const std::string & GID)` | #### Returns
`public GuildAdmin `[`GetAdminInterface`](#class_discord_bot_1_1_i_discord_client_1abc572bda621a1d6e4c13a42075c266fa)`(Guild g)` | #### Returns
`public Users `[`GetUsers`](#class_discord_bot_1_1_i_discord_client_1a6ec8fcb8af61eeb07e1d2c7e2bbc3e19)`()` | #### Returns
`public inline virtual  `[`~IDiscordClient`](#class_discord_bot_1_1_i_discord_client_1a8e0aaafccdbb6aa04007912a6139967e)`()` | 
`protected Controller `[`m_Controller`](#class_discord_bot_1_1_i_discord_client_1aefad0a44ac971140da71f8ef2f9306a1) | 
`protected Factory `[`m_QueueFactory`](#class_discord_bot_1_1_i_discord_client_1a9befa9ff7d23d2fe616064aef6d1f1ba) | 

## Members

#### `public inline  `[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client_1af4dcaa48b418a83ff2a50c61750b676a)`()` 

#### `public template<>`  <br/>`inline void `[`RegisterController`](#class_discord_bot_1_1_i_discord_client_1a040cc1da9bae74fcd74cab86edcd2fc2)`(Args &&... args)` 

Registers a controller for this client. This controller receives all events of the client.

**See also**: [IController](#class_discord_bot_1_1_i_controller) for more informations.

#### Parameters
* `T` Derived class of [IController](#class_discord_bot_1_1_i_controller)

* `...Args` Arguments which are passed to the constructer of the controller.

#### `public template<>`  <br/>`inline void `[`RegisterMusicQueue`](#class_discord_bot_1_1_i_discord_client_1abd3b3e9d68d83e2d4fa7033e877b4626)`(Args &&... args)` 

Registers a music queue template for this client. This queue type will created for each connected voice server and handles the audio.

#### Parameters
* `T` Derived class of [IMusicQueue](#class_discord_bot_1_1_i_music_queue)

* `...Args` Arguments which are passed to the constructer of the music queue.

#### `public inline Controller `[`GetCurrentController`](#class_discord_bot_1_1_i_discord_client_1aed9c1f3ebbf00027c652bbbd5f1f2d5a)`()` 

#### Returns
Gets the controller which is associated with the client.

#### `public void `[`SetState`](#class_discord_bot_1_1_i_discord_client_1a81aa26592690c7952c2b4f2d2258b6bd)`(OnlineState state)` 

Sets the online status of the bot.

#### Parameters
* `state` Online state of the bot. 

**See also**: State.

#### `public void `[`SetAFK`](#class_discord_bot_1_1_i_discord_client_1a69a03ac581d00b014e990f0278ca6362)`(bool AFK)` 

Sets the bot AFK.

#### Parameters
* `AFK` True if the bot is afk.

#### `public void `[`SetActivity`](#class_discord_bot_1_1_i_discord_client_1a68402cb9321f06e728e5d8f260ce8c51)`(const std::string & Text,const std::string & URL)` 

Sets the "Playing" status text or sets the bot in streaming mode.

#### Parameters
* `Text` The text after "Playing" 

* `URL` [Optional] A url to twitch or youtube, if this url is set the bot "Streams" on these platforms.

#### `public void `[`AddToQueue`](#class_discord_bot_1_1_i_discord_client_1a9a9277a4ce79e8e8b618a3d30f8aa1ef)`(Guild guild,SongInfo Info)` 

Adds a song to the music queue.

#### Parameters
* `guild` The guild which is associated with the queue. 

* `Info` Song informations.

#### `public bool `[`StartSpeaking`](#class_discord_bot_1_1_i_discord_client_1a82c7f5b7a509e4fa039fa3629e92ee74)`(Channel channel)` 

Connects to the given channel and uses the queue to speak.

#### Parameters
* `channel` The voice channel to connect to.

#### Returns
Returns true if the connection succeeded.

#### `public bool `[`StartSpeaking`](#class_discord_bot_1_1_i_discord_client_1a6e06f669fdb311c7f749867e1e141f8c)`(Channel channel,AudioSource source)` 

Connects to the given channel and uses the source to speak.

#### Parameters
* `channel` The voice channel to connect to. 

* `source` The audio source for speaking.

#### Returns
Returns true if the connection succeeded.

#### `public void `[`PauseSpeaking`](#class_discord_bot_1_1_i_discord_client_1a0534158e6645b013430306740d33f820)`(Guild guild)` 

Pauses the audio source.

**See also**: [ResumeSpeaking](#class_discord_bot_1_1_i_discord_client_1ae7a5041c334af8a002a7cf74c0cd9d30) to continue streaming.

#### Parameters
* `guild` The guild to pause.

#### `public void `[`ResumeSpeaking`](#class_discord_bot_1_1_i_discord_client_1ae7a5041c334af8a002a7cf74c0cd9d30)`(Guild guild)` 

Resumes the audio source.

#### Parameters
* `guild` The guild to resume.

#### `public void `[`StopSpeaking`](#class_discord_bot_1_1_i_discord_client_1ad116e7f0ea9d26dbbddc5d8734a5aa56)`(Guild guild)` 

Stops the audio source.

#### Parameters
* `guild` The guild to stop.

#### `public void `[`RemoveSong`](#class_discord_bot_1_1_i_discord_client_1aa6baeb4247fc587157fc63d818d5d154)`(Channel channel,size_t Index)` 

Removes a song from the queue by its index.

#### `public void `[`RemoveSong`](#class_discord_bot_1_1_i_discord_client_1a984b99648d9efee75c546ecdd02bb7e5)`(Channel channel,const std::string & Name)` 

Removes a song from the queue by its title or part of the title.

#### `public void `[`Join`](#class_discord_bot_1_1_i_discord_client_1a7c94dca38b8e6a85c55e197facf5d90b)`(Channel channel)` 

Joins a audio channel.

#### Parameters
* `channel` The voice channel to join.

#### `public void `[`Leave`](#class_discord_bot_1_1_i_discord_client_1a804386469586ccf5f07ecbe2081e6d10)`(Guild guild)` 

Leaves the audio channel.

#### Parameters
* `guild` The guild to leave the voice channel.

#### `public void `[`SendMessage`](#class_discord_bot_1_1_i_discord_client_1adf448d2431aa2bd81231a84f76783f39)`(Channel channel,const std::string Text,Embed embed,bool TTS)` 

Sends a message to a given channel.

#### Parameters
* `channel` Text channel which will receive the message. 

* `Text` Text to send; 

* `TTS` True to enable tts.

#### `public void `[`SendMessage`](#class_discord_bot_1_1_i_discord_client_1a72e0ad357e433f61891099cced3d5feb)`(User user,const std::string Text,Embed embed,bool TTS)` 

Sends a message to a given user.

#### Parameters
* `user` Userwhich will receive the message. 

* `Text` Text to send; 

* `TTS` True to enable tts.

#### `public AudioSource `[`GetAudioSource`](#class_discord_bot_1_1_i_discord_client_1af8b9bc5e74a41864df1f0097b156fd56)`(Guild guild)` 

#### Returns
Returns the audio source for the given guild. Null if there is no audio source available.

#### `public MusicQueue `[`GetMusicQueue`](#class_discord_bot_1_1_i_discord_client_1ae793b7f726404d4847fb1e2175afea29)`(Guild guild)` 

#### Returns
Returns the music queue for the given guild. Null if there is no music queue available.

#### `public bool `[`IsPlaying`](#class_discord_bot_1_1_i_discord_client_1a959ba88e7bd473b5215aaaa8fa5f3810)`(Guild guild)` 

#### Returns
Returns true if a audio source is playing in the given guild.

#### `public void `[`Run`](#class_discord_bot_1_1_i_discord_client_1a691afe8d9b78ddc0fd0ab6dab7fa84b3)`()` 

Runs the bot. The call returns if you calls [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955).

**See also**: [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955)

#### `public void `[`Quit`](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955)`()` 

Quits the bot. And disconnects all voice states.

#### `public void `[`QuitAsync`](#class_discord_bot_1_1_i_discord_client_1af5aa50318eedb240da472fa49d02fe0c)`()` 

Same as [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) but as asynchronous call. Internally [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) is called.

**See also**: [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955)

#### `public User `[`GetBotUser`](#class_discord_bot_1_1_i_discord_client_1a67ffca8f161f8959646a678aa3e228eb)`()` 

#### Returns
Gets the bot user.

#### `public GuildMember `[`GetBotMember`](#class_discord_bot_1_1_i_discord_client_1abdcf0cad256306e73c774b3b7c5f775c)`(Guild guild)` 

#### Returns
Gets the bot guild member of a given guild.

#### `public Guilds `[`GetGuilds`](#class_discord_bot_1_1_i_discord_client_1af2e18f5e98535ac93a5c7b6aa8ccb1af)`()` 

#### Returns
Gets the list of all connected servers.

#### `public Guild `[`GetGuild`](#class_discord_bot_1_1_i_discord_client_1a89d6129fe0b958359c3694d83a463ef5)`(const std::string & GID)` 

#### Returns
Gets a guild object by its id or null.

#### `public GuildAdmin `[`GetAdminInterface`](#class_discord_bot_1_1_i_discord_client_1abc572bda621a1d6e4c13a42075c266fa)`(Guild g)` 

#### Returns
Gets the administrator interface for a given guild. Or null if g is null.

#### `public Users `[`GetUsers`](#class_discord_bot_1_1_i_discord_client_1a6ec8fcb8af61eeb07e1d2c7e2bbc3e19)`()` 

#### Returns
Gets a list of all users.

#### `public inline virtual  `[`~IDiscordClient`](#class_discord_bot_1_1_i_discord_client_1a8e0aaafccdbb6aa04007912a6139967e)`()` 

#### `protected Controller `[`m_Controller`](#class_discord_bot_1_1_i_discord_client_1aefad0a44ac971140da71f8ef2f9306a1) 

#### `protected Factory `[`m_QueueFactory`](#class_discord_bot_1_1_i_discord_client_1a9befa9ff7d23d2fe616064aef6d1f1ba) 

# class `DiscordBot::IFactory` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IFactory`](#class_discord_bot_1_1_i_factory_1a86b264a34905d25188dfbcc05b4e34ea)`()` | 
`public std::shared_ptr< Base > `[`Create`](#class_discord_bot_1_1_i_factory_1a23334f77cd25b41f895303e237e1aa2c)`()` | 
`public inline  `[`~IFactory`](#class_discord_bot_1_1_i_factory_1ae6c4c7bdf6ff778b73635d1592e6c843)`()` | 

## Members

#### `public inline  `[`IFactory`](#class_discord_bot_1_1_i_factory_1a86b264a34905d25188dfbcc05b4e34ea)`()` 

#### `public std::shared_ptr< Base > `[`Create`](#class_discord_bot_1_1_i_factory_1a23334f77cd25b41f895303e237e1aa2c)`()` 

#### `public inline  `[`~IFactory`](#class_discord_bot_1_1_i_factory_1ae6c4c7bdf6ff778b73635d1592e6c843)`()` 

# class `DiscordBot::IGuildAdmin` 

This interface covers all function where you need special rights on a server.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`IGuildAdmin`](#class_discord_bot_1_1_i_guild_admin_1ab3eaaa4d80d4f5617662de8c44ebb49c)`() = default` | 
`public void `[`ModifyMember`](#class_discord_bot_1_1_i_guild_admin_1ac0ce572548376db5eece3678877c56b6)`(const `[`CModifyMember`](#class_discord_bot_1_1_c_modify_member)` & mod)` | Modifies a member.
`public void `[`BanMember`](#class_discord_bot_1_1_i_guild_admin_1a202bfe6fce9f65f7d99c108e2b052d53)`(User member,const std::string & Reason,int DeleteMsgDays)` | Bans a member from the guild.
`public void `[`UnbanMember`](#class_discord_bot_1_1_i_guild_admin_1a1ca73d992baf68900e0b961218ccb96b)`(User user)` | Unbans a user.
`public std::vector< std::pair< std::string, User > > `[`GetGuildBans`](#class_discord_bot_1_1_i_guild_admin_1a35f6149eb4bc0c9dd8d17ef9decdeccb)`()` | > The bot needs following permission `BAN_MEMBERS`
`public void `[`KickMember`](#class_discord_bot_1_1_i_guild_admin_1ab8fe6bca15f8b9688a6308eb2b2a7b81)`(User member)` | Kicks a member from the guild.
`public void `[`CreateChannel`](#class_discord_bot_1_1_i_guild_admin_1a0782ef2c9533813c183225140bb43d47)`(const `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel)` & channel)` | Create a new channel.
`public void `[`ModifyChannel`](#class_discord_bot_1_1_i_guild_admin_1a3e2607f41504602f4307020084068a15)`(const `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel)` & channel)` | Modifies a channel.
`public void `[`DeleteChannel`](#class_discord_bot_1_1_i_guild_admin_1a74d100018210ae92ee710886e61101d2)`(Channel channel,const std::string & reason)` | Deletes a channel.
`public void `[`AddChannelAction`](#class_discord_bot_1_1_i_guild_admin_1ab7e6ed137f2b9dc4897e1acde5c6fa2b)`(Channel channel,Action action)` | Add an action to a channel which is triggered, if a given event occured.
`public void `[`RemoveChannelAction`](#class_discord_bot_1_1_i_guild_admin_1a5c2b1e95c1eb8610eca928884562a3e3)`(Channel channel,ActionType types)` | Removes an action from a channel.
`public virtual  `[`~IGuildAdmin`](#class_discord_bot_1_1_i_guild_admin_1a713b2a9c8ef2d302fb5409d345f1939e)`() = default` | 

## Members

#### `public  `[`IGuildAdmin`](#class_discord_bot_1_1_i_guild_admin_1ab3eaaa4d80d4f5617662de8c44ebb49c)`() = default` 

#### `public void `[`ModifyMember`](#class_discord_bot_1_1_i_guild_admin_1ac0ce572548376db5eece3678877c56b6)`(const `[`CModifyMember`](#class_discord_bot_1_1_c_modify_member)` & mod)` 

Modifies a member.

#### Parameters
* `mod` Modification object.

> The bot needs some permissions which you can find inside the ::CModifyMember class.

#### Exceptions
* `[CDiscordClientException](#class_discord_bot_1_1_c_discord_client_exception)` on error.

#### `public void `[`BanMember`](#class_discord_bot_1_1_i_guild_admin_1a202bfe6fce9f65f7d99c108e2b052d53)`(User member,const std::string & Reason,int DeleteMsgDays)` 

Bans a member from the guild.

#### Parameters
* `member` Member to ban. 

* `Reason` Ban reason. 

* `DeleteMsgDays` Deletes all messages of the banned user. (0 - 7 are valid values. -1 ignores the value.)

> The bot needs following permission `BAN_MEMBERS`

#### Exceptions
* `[CDiscordClientException](#class_discord_bot_1_1_c_discord_client_exception)` on error.

#### `public void `[`UnbanMember`](#class_discord_bot_1_1_i_guild_admin_1a1ca73d992baf68900e0b961218ccb96b)`(User user)` 

Unbans a user.

#### Parameters
* `guild` The guild were the user is banned. 

* `user` User which is banned.

> The bot needs following permission `BAN_MEMBERS`

#### Exceptions
* `[CDiscordClientException](#class_discord_bot_1_1_c_discord_client_exception)` on error.

#### `public std::vector< std::pair< std::string, User > > `[`GetGuildBans`](#class_discord_bot_1_1_i_guild_admin_1a35f6149eb4bc0c9dd8d17ef9decdeccb)`()` 

> The bot needs following permission `BAN_MEMBERS`

#### Returns
Returns a list of banned users of a guild. (ret.first = reason, ret.second = user)

#### `public void `[`KickMember`](#class_discord_bot_1_1_i_guild_admin_1ab8fe6bca15f8b9688a6308eb2b2a7b81)`(User member)` 

Kicks a member from the guild.

#### Parameters
* `member` Member to kick.

> The bot needs following permission `KICK_MEMBERS`

#### `public void `[`CreateChannel`](#class_discord_bot_1_1_i_guild_admin_1a0782ef2c9533813c183225140bb43d47)`(const `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel)` & channel)` 

Create a new channel.

#### Parameters
* `channel` Channel informations.

> The bot needs following permission `MANAGE_CHANNELS`

#### Exceptions
* `[CDiscordClientException](#class_discord_bot_1_1_c_discord_client_exception)` on error.

#### `public void `[`ModifyChannel`](#class_discord_bot_1_1_i_guild_admin_1a3e2607f41504602f4307020084068a15)`(const `[`CModifyChannel`](#class_discord_bot_1_1_c_modify_channel)` & channel)` 

Modifies a channel.

#### Parameters
* `channel` Channel informations.

> The bot needs following permission `MANAGE_CHANNELS`

#### Exceptions
* `[CDiscordClientException](#class_discord_bot_1_1_c_discord_client_exception)` on error.

#### `public void `[`DeleteChannel`](#class_discord_bot_1_1_i_guild_admin_1a74d100018210ae92ee710886e61101d2)`(Channel channel,const std::string & reason)` 

Deletes a channel.

#### Parameters
* `channel` Channel to delete.

This can't be undone. 

> The bot needs following permission `MANAGE_CHANNELS`

#### Exceptions
* `[CDiscordClientException](#class_discord_bot_1_1_c_discord_client_exception)` on error.

#### `public void `[`AddChannelAction`](#class_discord_bot_1_1_i_guild_admin_1ab7e6ed137f2b9dc4897e1acde5c6fa2b)`(Channel channel,Action action)` 

Add an action to a channel which is triggered, if a given event occured.

#### Parameters
* `channel` Channel to add the action to or null for all channels. 

* `action` Action which is triggered.

#### Exceptions
* `[CDiscordClientException](#class_discord_bot_1_1_c_discord_client_exception)` on error.

#### `public void `[`RemoveChannelAction`](#class_discord_bot_1_1_i_guild_admin_1a5c2b1e95c1eb8610eca928884562a3e3)`(Channel channel,ActionType types)` 

Removes an action from a channel.

#### Parameters
* `channel` Channel to remove the action from or null. 

* `types` Action types to remove

#### `public virtual  `[`~IGuildAdmin`](#class_discord_bot_1_1_i_guild_admin_1a713b2a9c8ef2d302fb5409d345f1939e)`() = default` 

# class `DiscordBot::IMusicQueue` 

Thread safe music queue interface.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IMusicQueue`](#class_discord_bot_1_1_i_music_queue_1aa3b772d0bb86ba8ece4eb2aef39ebe71)`()` | 
`public virtual void `[`AddSong`](#class_discord_bot_1_1_i_music_queue_1a2a986f305007bd1889c7f089f9311c89)`(SongInfo Info)` | Adds a song to the queue. Calls OnUpdate after the song is added. Called from the client.
`public virtual void `[`RemoveSong`](#class_discord_bot_1_1_i_music_queue_1ab8094ea664620c58ee44a2f6e6b49215)`(size_t Index)` | Removes a song at a given index. Calls OnRemove after removing the song.
`public virtual void `[`RemoveSong`](#class_discord_bot_1_1_i_music_queue_1a0ca9dbd15bcb24fd6a28be737c6c9845)`(std::string Name)` | Removes a song with a given name. Calls OnRemove after removing the song.
`public virtual void `[`ClearQueue`](#class_discord_bot_1_1_i_music_queue_1ac04de247d8f7af6e82a97a40d80ab2c2)`()` | Called if the queue finished playing. Calls OnRemove for each element.
`public virtual AudioSource `[`Next`](#class_discord_bot_1_1_i_music_queue_1a700a03cb50b7e1608d766df77df07202)`()` | #### Returns
`public bool `[`HasNext`](#class_discord_bot_1_1_i_music_queue_1a60f6524ef3e03e48c1f88d41205100bb)`()` | #### Returns
`public inline bool `[`NeedWait`](#class_discord_bot_1_1_i_music_queue_1a6ab84ffe6021fb9b3555e9f98500e463)`()` | Returns true if a song is not ready.
`public inline void `[`SetGuildID`](#class_discord_bot_1_1_i_music_queue_1a3cbb75f8a9c443fad31929c5db914735)`(const std::string & ID)` | 
`public inline void `[`SetOnWaitFinishCallback`](#class_discord_bot_1_1_i_music_queue_1a56b2a483858bf7cab32a630c0643600e)`(OnWaitFinish Call)` | Called by the client to the on wait finish callback.
`public inline virtual  `[`~IMusicQueue`](#class_discord_bot_1_1_i_music_queue_1a0493307a30be6a1e2875baca48b08208)`()` | 
`protected SongInfo `[`GetSong`](#class_discord_bot_1_1_i_music_queue_1a675deb083b627931cf76d6129bf6030e)`(size_t Index)` | #### Returns
`protected size_t `[`GetQueueIndex`](#class_discord_bot_1_1_i_music_queue_1ac00ed9e8fca62a7e95449093fca74aaf)`()` | #### Returns
`protected size_t `[`GetQueueSize`](#class_discord_bot_1_1_i_music_queue_1a8cfe9194240447bc3ae754af25061712)`()` | #### Returns
`protected void `[`WaitFinished`](#class_discord_bot_1_1_i_music_queue_1ad122d557904a6b61db2c5b740bcb16bb)`()` | Should called after Wait, if the song becomes ready. Calls OnNext.
`protected void `[`WaitFailed`](#class_discord_bot_1_1_i_music_queue_1ad5241edbbd9d54fca130eb1564b4e7d7)`()` | Should called after Wait, if the song becomes not ready. Calls indirect Next.
`protected inline virtual void `[`OnUpdate`](#class_discord_bot_1_1_i_music_queue_1a4abec0a2e332c45adaa81fcc8d4c7a49)`(SongInfo Info,size_t Index)` | Called after adding songs to the queue.
`protected inline virtual void `[`OnRemove`](#class_discord_bot_1_1_i_music_queue_1ae2e0b8194de947106cef4e0a91d86fb1)`(SongInfo Info,size_t Index)` | Called after removing a song from the queue.
`protected inline virtual void `[`OnFinishPlaying`](#class_discord_bot_1_1_i_music_queue_1a9b8d03cdc79fbf9f655ff30337153bde)`(SongInfo Info)` | Called if the song is finished playing.
`protected AudioSource `[`OnNext`](#class_discord_bot_1_1_i_music_queue_1a8f5ed440a6f52a21a5d2272dd198553e)`(SongInfo Info)` | Called by Next, if a audiosource if needed.

## Members

#### `public inline  `[`IMusicQueue`](#class_discord_bot_1_1_i_music_queue_1aa3b772d0bb86ba8ece4eb2aef39ebe71)`()` 

#### `public virtual void `[`AddSong`](#class_discord_bot_1_1_i_music_queue_1a2a986f305007bd1889c7f089f9311c89)`(SongInfo Info)` 

Adds a song to the queue. Calls OnUpdate after the song is added. Called from the client.

#### Parameters
* `Info` The new song to insert.

#### `public virtual void `[`RemoveSong`](#class_discord_bot_1_1_i_music_queue_1ab8094ea664620c58ee44a2f6e6b49215)`(size_t Index)` 

Removes a song at a given index. Calls OnRemove after removing the song.

#### Parameters
* `Index` The song index to remove.

#### `public virtual void `[`RemoveSong`](#class_discord_bot_1_1_i_music_queue_1a0ca9dbd15bcb24fd6a28be737c6c9845)`(std::string Name)` 

Removes a song with a given name. Calls OnRemove after removing the song.

#### Parameters
* `Name` Name or part of the name to remove.

#### `public virtual void `[`ClearQueue`](#class_discord_bot_1_1_i_music_queue_1ac04de247d8f7af6e82a97a40d80ab2c2)`()` 

Called if the queue finished playing. Calls OnRemove for each element.

#### `public virtual AudioSource `[`Next`](#class_discord_bot_1_1_i_music_queue_1a700a03cb50b7e1608d766df77df07202)`()` 

#### Returns
Returns a audio source for the next song. If a song is not ready call Wait and return null.

#### `public bool `[`HasNext`](#class_discord_bot_1_1_i_music_queue_1a60f6524ef3e03e48c1f88d41205100bb)`()` 

#### Returns
Returns true if there is a next song.

#### `public inline bool `[`NeedWait`](#class_discord_bot_1_1_i_music_queue_1a6ab84ffe6021fb9b3555e9f98500e463)`()` 

Returns true if a song is not ready.

#### `public inline void `[`SetGuildID`](#class_discord_bot_1_1_i_music_queue_1a3cbb75f8a9c443fad31929c5db914735)`(const std::string & ID)` 

#### `public inline void `[`SetOnWaitFinishCallback`](#class_discord_bot_1_1_i_music_queue_1a56b2a483858bf7cab32a630c0643600e)`(OnWaitFinish Call)` 

Called by the client to the on wait finish callback.

#### `public inline virtual  `[`~IMusicQueue`](#class_discord_bot_1_1_i_music_queue_1a0493307a30be6a1e2875baca48b08208)`()` 

#### `protected SongInfo `[`GetSong`](#class_discord_bot_1_1_i_music_queue_1a675deb083b627931cf76d6129bf6030e)`(size_t Index)` 

#### Returns
Gets the song at a given index. Returns null if the index is out of bounds.

#### `protected size_t `[`GetQueueIndex`](#class_discord_bot_1_1_i_music_queue_1ac00ed9e8fca62a7e95449093fca74aaf)`()` 

#### Returns
Gets the current queue index.

#### `protected size_t `[`GetQueueSize`](#class_discord_bot_1_1_i_music_queue_1a8cfe9194240447bc3ae754af25061712)`()` 

#### Returns
Gets the current queue size.

#### `protected void `[`WaitFinished`](#class_discord_bot_1_1_i_music_queue_1ad122d557904a6b61db2c5b740bcb16bb)`()` 

Should called after Wait, if the song becomes ready. Calls OnNext.

#### `protected void `[`WaitFailed`](#class_discord_bot_1_1_i_music_queue_1ad5241edbbd9d54fca130eb1564b4e7d7)`()` 

Should called after Wait, if the song becomes not ready. Calls indirect Next.

#### `protected inline virtual void `[`OnUpdate`](#class_discord_bot_1_1_i_music_queue_1a4abec0a2e332c45adaa81fcc8d4c7a49)`(SongInfo Info,size_t Index)` 

Called after adding songs to the queue.

#### Parameters
* `Info` Song which was added. 

* `Index` Index inside the queue.

#### `protected inline virtual void `[`OnRemove`](#class_discord_bot_1_1_i_music_queue_1ae2e0b8194de947106cef4e0a91d86fb1)`(SongInfo Info,size_t Index)` 

Called after removing a song from the queue.

#### Parameters
* `Info` Song which was removed. 

* `Index` Old index inside the queue.

#### `protected inline virtual void `[`OnFinishPlaying`](#class_discord_bot_1_1_i_music_queue_1a9b8d03cdc79fbf9f655ff30337153bde)`(SongInfo Info)` 

Called if the song is finished playing.

#### Parameters
* `Info` Song which finished playing.

#### `protected AudioSource `[`OnNext`](#class_discord_bot_1_1_i_music_queue_1a8f5ed440a6f52a21a5d2272dd198553e)`(SongInfo Info)` 

Called by Next, if a audiosource if needed.

#### Parameters
* `Info` Song to play.

#### Returns
Returns a new audio source to play or null if the song isn't ready.

# struct `DiscordBot::SCommandDescription` 

Describes the command.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`Cmd`](#struct_discord_bot_1_1_s_command_description_1afa8eae597f4063dac71d496dbfb2d4e3) | Command name.
`public std::string `[`Description`](#struct_discord_bot_1_1_s_command_description_1aeb5298fbc929f846b3a6c66ef7488c73) | Command description. Shows in the help dialog.
`public int `[`ParamCount`](#struct_discord_bot_1_1_s_command_description_1a89f94766cc7539f84ef3ee83706a701a) | Expected parameter count.
`public std::string `[`ParamDelimiter`](#struct_discord_bot_1_1_s_command_description_1ac19910ef0004f879b5419a730ecc9bc7) | Delimiter for multiple parameters.
`public AccessMode `[`Mode`](#struct_discord_bot_1_1_s_command_description_1adcf9fc9d8dfd208dd64972492ac427b7) | Access mode for this command. This is the default mode for a new server. The owner can access all commands.

## Members

#### `public std::string `[`Cmd`](#struct_discord_bot_1_1_s_command_description_1afa8eae597f4063dac71d496dbfb2d4e3) 

Command name.

#### `public std::string `[`Description`](#struct_discord_bot_1_1_s_command_description_1aeb5298fbc929f846b3a6c66ef7488c73) 

Command description. Shows in the help dialog.

#### `public int `[`ParamCount`](#struct_discord_bot_1_1_s_command_description_1a89f94766cc7539f84ef3ee83706a701a) 

Expected parameter count.

#### `public std::string `[`ParamDelimiter`](#struct_discord_bot_1_1_s_command_description_1ac19910ef0004f879b5419a730ecc9bc7) 

Delimiter for multiple parameters.

#### `public AccessMode `[`Mode`](#struct_discord_bot_1_1_s_command_description_1adcf9fc9d8dfd208dd64972492ac427b7) 

Access mode for this command. This is the default mode for a new server. The owner can access all commands.

**See also**: AccessMode

# struct `DiscordBot::SMention` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public MentionTypes `[`Type`](#struct_discord_bot_1_1_s_mention_1aa1c673da9bfe4ad9def3c3e9e2f457b5) | 
`public std::string `[`ID`](#struct_discord_bot_1_1_s_mention_1a82fdde4c6e4a7cb1e8c29c4dac43cc81) | 

## Members

#### `public MentionTypes `[`Type`](#struct_discord_bot_1_1_s_mention_1aa1c673da9bfe4ad9def3c3e9e2f457b5) 

#### `public std::string `[`ID`](#struct_discord_bot_1_1_s_mention_1a82fdde4c6e4a7cb1e8c29c4dac43cc81) 

# struct `DiscordBot::CFactory::gen` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `DiscordBot::CFactory::gen< 0, S... >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`typedef `[`Seq`](#struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4_1a93d18f0f3c7f9a5a23cd26602002c2e0) | 

## Members

#### `typedef `[`Seq`](#struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4_1a93d18f0f3c7f9a5a23cd26602002c2e0) 

# struct `DiscordBot::atomic::locked_ref` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`locked_ref`](#struct_discord_bot_1_1atomic_1_1locked__ref_1adcfcd4db5faf879d65b1fce85d5149dd)`(std::recursive_mutex & lock,T * ref)` | 
`public inline T * `[`operator->`](#struct_discord_bot_1_1atomic_1_1locked__ref_1adffe8e15a3d92762199a05578435cd42)`()` | 
`public inline  `[`~locked_ref`](#struct_discord_bot_1_1atomic_1_1locked__ref_1a5df5e45f4e678b87bb546a44dbe29fa0)`()` | 

## Members

#### `public inline  `[`locked_ref`](#struct_discord_bot_1_1atomic_1_1locked__ref_1adcfcd4db5faf879d65b1fce85d5149dd)`(std::recursive_mutex & lock,T * ref)` 

#### `public inline T * `[`operator->`](#struct_discord_bot_1_1atomic_1_1locked__ref_1adffe8e15a3d92762199a05578435cd42)`()` 

#### `public inline  `[`~locked_ref`](#struct_discord_bot_1_1atomic_1_1locked__ref_1a5df5e45f4e678b87bb546a44dbe29fa0)`()` 

# struct `DiscordBot::CFactory::seq` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

Generated by [Moxygen](https://sourcey.com/moxygen)