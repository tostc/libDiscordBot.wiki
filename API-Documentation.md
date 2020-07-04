# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[`DiscordBot`](#namespace_discord_bot) | 
`struct `[`DiscordBot::CFactory::gen`](#struct_discord_bot_1_1_c_factory_1_1gen) | 
`struct `[`DiscordBot::CFactory::gen< 0, S... >`](#struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4) | 
`struct `[`DiscordBot::CFactory::seq`](#struct_discord_bot_1_1_c_factory_1_1seq) | 

# namespace `DiscordBot` <a id="namespace_discord_bot"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`AccessMode`](#_i_controller_8hpp_1a8e603eac4deec7f646df195f5272703c)            | Access modes for commands.
`enum `[`Intent`](#_i_discord_client_8hpp_1a8ca3f125bd51825b5417e97b03d9fe0b)            | 
`enum `[`ActivityType`](#_activity_8hpp_1afea4e24fffced8580cf8fc590c78b6f9)            | 
`enum `[`ActivityFlags`](#_activity_8hpp_1adeb02e7495adc02a35a92125359684a2)            | 
`enum `[`ChannelTypes`](#_channel_8hpp_1a5612e2bc368a68a1148fca8ca3626dab)            | 
`enum `[`OnlineState`](#_online_state_8hpp_1a9516131127215088437b9032d8cfc808)            | Online state of the bot.
`enum `[`Permission`](#_role_8hpp_1a2a6920ddf042babc0b2bd58c27497836)            | Permission bits for different roles. For more info see [here](https://discord.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags).
`enum `[`UserFlags`](#_user_8hpp_1a8733362fa0116c52af53b3bed9d27cb7)            | 
`enum `[`PremiumTypes`](#_user_8hpp_1a87f15d92880eed83d467a131ee2e09c6)            | 
`public DISCORDBOT_EXPORT std::string `[`AccessModeToString`](#_i_controller_8hpp_1a2aad6e8baf284e7d851df1043b7fb3a8)`(AccessMode Mode)`            | 
`public inline Intent `[`operator\|`](#_i_discord_client_8hpp_1a694e838599e3ec1962b81f6823459540)`(Intent lhs,Intent rhs)`            | 
`public inline ActivityFlags `[`operator\|`](#_activity_8hpp_1ae682e579e94012b6a65acadef1386af3)`(ActivityFlags lhs,ActivityFlags rhs)`            | 
`public inline Permission `[`operator\|`](#_role_8hpp_1a6f4b5b69e2b5ef40850362e97b873196)`(Permission lhs,Permission rhs)`            | 
`public inline Permission `[`operator&`](#_role_8hpp_1a27c2bcc0e4b1411321261f35931ce2e8)`(Permission lhs,Permission rhs)`            | 
`class `[`DiscordBot::CActivity`](#class_discord_bot_1_1_c_activity) | 
`class `[`DiscordBot::CChannel`](#class_discord_bot_1_1_c_channel) | 
`class `[`DiscordBot::CCommandContext`](#class_discord_bot_1_1_c_command_context) | Contains all informations about a command which was sended.
`class `[`DiscordBot::CEmbed`](#class_discord_bot_1_1_c_embed) | 
`class `[`DiscordBot::CFactory`](#class_discord_bot_1_1_c_factory) | 
`class `[`DiscordBot::CGuild`](#class_discord_bot_1_1_c_guild) | 
`class `[`DiscordBot::CGuildMember`](#class_discord_bot_1_1_c_guild_member) | 
`class `[`DiscordBot::CMessage`](#class_discord_bot_1_1_c_message) | 
`class `[`DiscordBot::CParty`](#class_discord_bot_1_1_c_party) | 
`class `[`DiscordBot::CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites) | 
`class `[`DiscordBot::CRole`](#class_discord_bot_1_1_c_role) | 
`class `[`DiscordBot::CSecrets`](#class_discord_bot_1_1_c_secrets) | 
`class `[`DiscordBot::CSongInfo`](#class_discord_bot_1_1_c_song_info) | 
`class `[`DiscordBot::CUser`](#class_discord_bot_1_1_c_user) | 
`class `[`DiscordBot::CVoiceState`](#class_discord_bot_1_1_c_voice_state) | 
`class `[`DiscordBot::IAudioSource`](#class_discord_bot_1_1_i_audio_source) | Interface for voice connections.
`class `[`DiscordBot::ICommand`](#class_discord_bot_1_1_i_command) | Interface to handle commands.
`class `[`DiscordBot::ICommandsConfig`](#class_discord_bot_1_1_i_commands_config) | 
`class `[`DiscordBot::IController`](#class_discord_bot_1_1_i_controller) | Controller interface which receives events from the client.
`class `[`DiscordBot::IDiscordClient`](#class_discord_bot_1_1_i_discord_client) | 
`class `[`DiscordBot::IFactory`](#class_discord_bot_1_1_i_factory) | 
`class `[`DiscordBot::IMusicQueue`](#class_discord_bot_1_1_i_music_queue) | Thread safe music queue interface.
`struct `[`DiscordBot::SCommandDescription`](#struct_discord_bot_1_1_s_command_description) | Describes the command.

## Members

#### `enum `[`AccessMode`](#_i_controller_8hpp_1a8e603eac4deec7f646df195f5272703c) <a id="_i_controller_8hpp_1a8e603eac4deec7f646df195f5272703c"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
OWNER            | This command can only be accessed by the owner.
ROLE            | This command can only be accessed by a given role.
EVERYBODY            | Free for all.

Access modes for commands.

#### `enum `[`Intent`](#_i_discord_client_8hpp_1a8ca3f125bd51825b5417e97b03d9fe0b) <a id="_i_discord_client_8hpp_1a8ca3f125bd51825b5417e97b03d9fe0b"></a>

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

#### `enum `[`ActivityType`](#_activity_8hpp_1afea4e24fffced8580cf8fc590c78b6f9) <a id="_activity_8hpp_1afea4e24fffced8580cf8fc590c78b6f9"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
GAME            | 
STREAMING            | 
LISTENING            | 
CUSTOM            | 

#### `enum `[`ActivityFlags`](#_activity_8hpp_1adeb02e7495adc02a35a92125359684a2) <a id="_activity_8hpp_1adeb02e7495adc02a35a92125359684a2"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
INSTANCE            | 
JOIN            | 
SPECTATE            | 
JOIN_REQUEST            | 
SYNC            | 
PLAY            | 

#### `enum `[`ChannelTypes`](#_channel_8hpp_1a5612e2bc368a68a1148fca8ca3626dab) <a id="_channel_8hpp_1a5612e2bc368a68a1148fca8ca3626dab"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
GUILD_TEXT            | 
DM            | 
GUILD_VOICE            | 
GROUP_DM            | 
GUILD_CATEGORY            | 
GUILD_NEWS            | 
GUILD_STORE            | 

#### `enum `[`OnlineState`](#_online_state_8hpp_1a9516131127215088437b9032d8cfc808) <a id="_online_state_8hpp_1a9516131127215088437b9032d8cfc808"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
ONLINE            | 
DND            | 
IDLE            | 
INVISIBLE            | 
OFFLINE            | 

Online state of the bot.

#### `enum `[`Permission`](#_role_8hpp_1a2a6920ddf042babc0b2bd58c27497836) <a id="_role_8hpp_1a2a6920ddf042babc0b2bd58c27497836"></a>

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

#### `enum `[`UserFlags`](#_user_8hpp_1a8733362fa0116c52af53b3bed9d27cb7) <a id="_user_8hpp_1a8733362fa0116c52af53b3bed9d27cb7"></a>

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

#### `enum `[`PremiumTypes`](#_user_8hpp_1a87f15d92880eed83d467a131ee2e09c6) <a id="_user_8hpp_1a87f15d92880eed83d467a131ee2e09c6"></a>

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
NONE            | 
NITRO_CLASSIC            | 
NITRO            | 

#### `public DISCORDBOT_EXPORT std::string `[`AccessModeToString`](#_i_controller_8hpp_1a2aad6e8baf284e7d851df1043b7fb3a8)`(AccessMode Mode)` <a id="_i_controller_8hpp_1a2aad6e8baf284e7d851df1043b7fb3a8"></a>

#### `public inline Intent `[`operator|`](#_i_discord_client_8hpp_1a694e838599e3ec1962b81f6823459540)`(Intent lhs,Intent rhs)` <a id="_i_discord_client_8hpp_1a694e838599e3ec1962b81f6823459540"></a>

#### `public inline ActivityFlags `[`operator|`](#_activity_8hpp_1ae682e579e94012b6a65acadef1386af3)`(ActivityFlags lhs,ActivityFlags rhs)` <a id="_activity_8hpp_1ae682e579e94012b6a65acadef1386af3"></a>

#### `public inline Permission `[`operator|`](#_role_8hpp_1a6f4b5b69e2b5ef40850362e97b873196)`(Permission lhs,Permission rhs)` <a id="_role_8hpp_1a6f4b5b69e2b5ef40850362e97b873196"></a>

#### `public inline Permission `[`operator&`](#_role_8hpp_1a27c2bcc0e4b1411321261f35931ce2e8)`(Permission lhs,Permission rhs)` <a id="_role_8hpp_1a27c2bcc0e4b1411321261f35931ce2e8"></a>

# class `DiscordBot::CActivity` <a id="class_discord_bot_1_1_c_activity"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`Name`](#class_discord_bot_1_1_c_activity_1ab85c5eef3663dba397ab1d0712f2b8ff) | 
`public ActivityType `[`Type`](#class_discord_bot_1_1_c_activity_1a4e55628b53e7a4d868acf400ca99ffbf) | 
`public std::string `[`URL`](#class_discord_bot_1_1_c_activity_1a072d0a217c4e74da2d11a84c24362e15) | 
`public int `[`CreatedAt`](#class_discord_bot_1_1_c_activity_1a9db2b77566b8cae399100211dd27830c) | 
`public int `[`StartTime`](#class_discord_bot_1_1_c_activity_1a7ef22118c6f48ee0fa2f2a9838ff3c45) | 
`public int `[`EndTime`](#class_discord_bot_1_1_c_activity_1a8fa8922cf0dfe82ed909fc7036fd1721) | 
`public std::string `[`AppID`](#class_discord_bot_1_1_c_activity_1a3aed341ab0f4c919aa6fc0b4b355f09e) | 
`public std::string `[`Details`](#class_discord_bot_1_1_c_activity_1a13efc628d209aa0c31847df881aaa7d9) | 
`public std::string `[`State`](#class_discord_bot_1_1_c_activity_1a70abd3c44ab54399095f05b4405bf291) | 
`public Party `[`PartyObject`](#class_discord_bot_1_1_c_activity_1a7078aa2046d9f1e35aa4d8ed9aa788f3) | 
`public Secrets `[`Secret`](#class_discord_bot_1_1_c_activity_1aa3e0517d4aa6eeac0a1eb4666cdd8fe7) | 
`public bool `[`Instance`](#class_discord_bot_1_1_c_activity_1a498c3f9c8a10909045c95ef80e29084b) | 
`public ActivityFlags `[`Flags`](#class_discord_bot_1_1_c_activity_1a60af55a0a9432f1aed5958ebebc4bf50) | 
`public inline  `[`CActivity`](#class_discord_bot_1_1_c_activity_1adb686634e0d2a1af020af501f63e84f5)`()` | 
`public inline  `[`~CActivity`](#class_discord_bot_1_1_c_activity_1a025d5218a980de38c32eeb3cdd2eb486)`()` | 

## Members

#### `public std::string `[`Name`](#class_discord_bot_1_1_c_activity_1ab85c5eef3663dba397ab1d0712f2b8ff) <a id="class_discord_bot_1_1_c_activity_1ab85c5eef3663dba397ab1d0712f2b8ff"></a>

#### `public ActivityType `[`Type`](#class_discord_bot_1_1_c_activity_1a4e55628b53e7a4d868acf400ca99ffbf) <a id="class_discord_bot_1_1_c_activity_1a4e55628b53e7a4d868acf400ca99ffbf"></a>

#### `public std::string `[`URL`](#class_discord_bot_1_1_c_activity_1a072d0a217c4e74da2d11a84c24362e15) <a id="class_discord_bot_1_1_c_activity_1a072d0a217c4e74da2d11a84c24362e15"></a>

#### `public int `[`CreatedAt`](#class_discord_bot_1_1_c_activity_1a9db2b77566b8cae399100211dd27830c) <a id="class_discord_bot_1_1_c_activity_1a9db2b77566b8cae399100211dd27830c"></a>

#### `public int `[`StartTime`](#class_discord_bot_1_1_c_activity_1a7ef22118c6f48ee0fa2f2a9838ff3c45) <a id="class_discord_bot_1_1_c_activity_1a7ef22118c6f48ee0fa2f2a9838ff3c45"></a>

#### `public int `[`EndTime`](#class_discord_bot_1_1_c_activity_1a8fa8922cf0dfe82ed909fc7036fd1721) <a id="class_discord_bot_1_1_c_activity_1a8fa8922cf0dfe82ed909fc7036fd1721"></a>

#### `public std::string `[`AppID`](#class_discord_bot_1_1_c_activity_1a3aed341ab0f4c919aa6fc0b4b355f09e) <a id="class_discord_bot_1_1_c_activity_1a3aed341ab0f4c919aa6fc0b4b355f09e"></a>

#### `public std::string `[`Details`](#class_discord_bot_1_1_c_activity_1a13efc628d209aa0c31847df881aaa7d9) <a id="class_discord_bot_1_1_c_activity_1a13efc628d209aa0c31847df881aaa7d9"></a>

#### `public std::string `[`State`](#class_discord_bot_1_1_c_activity_1a70abd3c44ab54399095f05b4405bf291) <a id="class_discord_bot_1_1_c_activity_1a70abd3c44ab54399095f05b4405bf291"></a>

#### `public Party `[`PartyObject`](#class_discord_bot_1_1_c_activity_1a7078aa2046d9f1e35aa4d8ed9aa788f3) <a id="class_discord_bot_1_1_c_activity_1a7078aa2046d9f1e35aa4d8ed9aa788f3"></a>

#### `public Secrets `[`Secret`](#class_discord_bot_1_1_c_activity_1aa3e0517d4aa6eeac0a1eb4666cdd8fe7) <a id="class_discord_bot_1_1_c_activity_1aa3e0517d4aa6eeac0a1eb4666cdd8fe7"></a>

#### `public bool `[`Instance`](#class_discord_bot_1_1_c_activity_1a498c3f9c8a10909045c95ef80e29084b) <a id="class_discord_bot_1_1_c_activity_1a498c3f9c8a10909045c95ef80e29084b"></a>

#### `public ActivityFlags `[`Flags`](#class_discord_bot_1_1_c_activity_1a60af55a0a9432f1aed5958ebebc4bf50) <a id="class_discord_bot_1_1_c_activity_1a60af55a0a9432f1aed5958ebebc4bf50"></a>

#### `public inline  `[`CActivity`](#class_discord_bot_1_1_c_activity_1adb686634e0d2a1af020af501f63e84f5)`()` <a id="class_discord_bot_1_1_c_activity_1adb686634e0d2a1af020af501f63e84f5"></a>

#### `public inline  `[`~CActivity`](#class_discord_bot_1_1_c_activity_1a025d5218a980de38c32eeb3cdd2eb486)`()` <a id="class_discord_bot_1_1_c_activity_1a025d5218a980de38c32eeb3cdd2eb486"></a>

# class `DiscordBot::CChannel` <a id="class_discord_bot_1_1_c_channel"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`ID`](#class_discord_bot_1_1_c_channel_1a8f06239dc88a49031bb2fec68628f8f9) | 
`public ChannelTypes `[`Type`](#class_discord_bot_1_1_c_channel_1a5d6593ba0f55f1ebb8d0a17183e7c805) | 
`public std::string `[`GuildID`](#class_discord_bot_1_1_c_channel_1a8a6f5703db9365541928e9d1c40a2cb8) | 
`public int `[`Position`](#class_discord_bot_1_1_c_channel_1a12c669e233f98b17e74f8613eb0bbdbc) | 
`public std::vector< PermissionOverwrites > `[`Overwrites`](#class_discord_bot_1_1_c_channel_1a125f0680730e6ac30d957a733a49ad14) | 
`public std::string `[`Name`](#class_discord_bot_1_1_c_channel_1ac15556e9329fe5087d151c39e7e68d70) | 
`public std::string `[`Topic`](#class_discord_bot_1_1_c_channel_1ac43ce35df3d7902a923d143ad898081a) | 
`public bool `[`NSFW`](#class_discord_bot_1_1_c_channel_1a5a0b5dd6ae174b2e08935fc365e6dca8) | 
`public std::string `[`LastMessageID`](#class_discord_bot_1_1_c_channel_1ac19c0ebc328fa066634b3d20c1442a6b) | 
`public int `[`Bitrate`](#class_discord_bot_1_1_c_channel_1ab8ba9a9e6f0925ed2ae01bf770d21cf2) | 
`public int `[`UserLimit`](#class_discord_bot_1_1_c_channel_1a6786fbb58164984b10d9033948ec3baf) | 
`public int `[`RateLimit`](#class_discord_bot_1_1_c_channel_1a6befb365c9e6ec8f092d0a2de65c7dbd) | 
`public std::vector< User > `[`Recipients`](#class_discord_bot_1_1_c_channel_1ae4285691f4cc4a6a0a49045eb3795d53) | 
`public std::string `[`Icon`](#class_discord_bot_1_1_c_channel_1aaea4e6bec139d625aa12c79a2a2b9282) | 
`public std::string `[`OwnerID`](#class_discord_bot_1_1_c_channel_1a382bbda6c8e4d93182ebcebd09b582f9) | 
`public std::string `[`AppID`](#class_discord_bot_1_1_c_channel_1ae5a262a3cd1973e0e30914530a9a1db0) | 
`public std::string `[`ParentID`](#class_discord_bot_1_1_c_channel_1a7c708b1622a4a6bfc8bac48f48d09153) | 
`public std::string `[`LastPinTimestamp`](#class_discord_bot_1_1_c_channel_1a9718f69ea14e9485434e799ab3f347b6) | 
`public inline  `[`CChannel`](#class_discord_bot_1_1_c_channel_1a38a94f999a129090069c7c00a250acae)`()` | 
`public inline  `[`~CChannel`](#class_discord_bot_1_1_c_channel_1a5c6ff1f1ecea7fcc509638a4a271e9ef)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_channel_1a8f06239dc88a49031bb2fec68628f8f9) <a id="class_discord_bot_1_1_c_channel_1a8f06239dc88a49031bb2fec68628f8f9"></a>

#### `public ChannelTypes `[`Type`](#class_discord_bot_1_1_c_channel_1a5d6593ba0f55f1ebb8d0a17183e7c805) <a id="class_discord_bot_1_1_c_channel_1a5d6593ba0f55f1ebb8d0a17183e7c805"></a>

#### `public std::string `[`GuildID`](#class_discord_bot_1_1_c_channel_1a8a6f5703db9365541928e9d1c40a2cb8) <a id="class_discord_bot_1_1_c_channel_1a8a6f5703db9365541928e9d1c40a2cb8"></a>

#### `public int `[`Position`](#class_discord_bot_1_1_c_channel_1a12c669e233f98b17e74f8613eb0bbdbc) <a id="class_discord_bot_1_1_c_channel_1a12c669e233f98b17e74f8613eb0bbdbc"></a>

#### `public std::vector< PermissionOverwrites > `[`Overwrites`](#class_discord_bot_1_1_c_channel_1a125f0680730e6ac30d957a733a49ad14) <a id="class_discord_bot_1_1_c_channel_1a125f0680730e6ac30d957a733a49ad14"></a>

#### `public std::string `[`Name`](#class_discord_bot_1_1_c_channel_1ac15556e9329fe5087d151c39e7e68d70) <a id="class_discord_bot_1_1_c_channel_1ac15556e9329fe5087d151c39e7e68d70"></a>

#### `public std::string `[`Topic`](#class_discord_bot_1_1_c_channel_1ac43ce35df3d7902a923d143ad898081a) <a id="class_discord_bot_1_1_c_channel_1ac43ce35df3d7902a923d143ad898081a"></a>

#### `public bool `[`NSFW`](#class_discord_bot_1_1_c_channel_1a5a0b5dd6ae174b2e08935fc365e6dca8) <a id="class_discord_bot_1_1_c_channel_1a5a0b5dd6ae174b2e08935fc365e6dca8"></a>

#### `public std::string `[`LastMessageID`](#class_discord_bot_1_1_c_channel_1ac19c0ebc328fa066634b3d20c1442a6b) <a id="class_discord_bot_1_1_c_channel_1ac19c0ebc328fa066634b3d20c1442a6b"></a>

#### `public int `[`Bitrate`](#class_discord_bot_1_1_c_channel_1ab8ba9a9e6f0925ed2ae01bf770d21cf2) <a id="class_discord_bot_1_1_c_channel_1ab8ba9a9e6f0925ed2ae01bf770d21cf2"></a>

#### `public int `[`UserLimit`](#class_discord_bot_1_1_c_channel_1a6786fbb58164984b10d9033948ec3baf) <a id="class_discord_bot_1_1_c_channel_1a6786fbb58164984b10d9033948ec3baf"></a>

#### `public int `[`RateLimit`](#class_discord_bot_1_1_c_channel_1a6befb365c9e6ec8f092d0a2de65c7dbd) <a id="class_discord_bot_1_1_c_channel_1a6befb365c9e6ec8f092d0a2de65c7dbd"></a>

#### `public std::vector< User > `[`Recipients`](#class_discord_bot_1_1_c_channel_1ae4285691f4cc4a6a0a49045eb3795d53) <a id="class_discord_bot_1_1_c_channel_1ae4285691f4cc4a6a0a49045eb3795d53"></a>

#### `public std::string `[`Icon`](#class_discord_bot_1_1_c_channel_1aaea4e6bec139d625aa12c79a2a2b9282) <a id="class_discord_bot_1_1_c_channel_1aaea4e6bec139d625aa12c79a2a2b9282"></a>

#### `public std::string `[`OwnerID`](#class_discord_bot_1_1_c_channel_1a382bbda6c8e4d93182ebcebd09b582f9) <a id="class_discord_bot_1_1_c_channel_1a382bbda6c8e4d93182ebcebd09b582f9"></a>

#### `public std::string `[`AppID`](#class_discord_bot_1_1_c_channel_1ae5a262a3cd1973e0e30914530a9a1db0) <a id="class_discord_bot_1_1_c_channel_1ae5a262a3cd1973e0e30914530a9a1db0"></a>

#### `public std::string `[`ParentID`](#class_discord_bot_1_1_c_channel_1a7c708b1622a4a6bfc8bac48f48d09153) <a id="class_discord_bot_1_1_c_channel_1a7c708b1622a4a6bfc8bac48f48d09153"></a>

#### `public std::string `[`LastPinTimestamp`](#class_discord_bot_1_1_c_channel_1a9718f69ea14e9485434e799ab3f347b6) <a id="class_discord_bot_1_1_c_channel_1a9718f69ea14e9485434e799ab3f347b6"></a>

#### `public inline  `[`CChannel`](#class_discord_bot_1_1_c_channel_1a38a94f999a129090069c7c00a250acae)`()` <a id="class_discord_bot_1_1_c_channel_1a38a94f999a129090069c7c00a250acae"></a>

#### `public inline  `[`~CChannel`](#class_discord_bot_1_1_c_channel_1a5c6ff1f1ecea7fcc509638a4a271e9ef)`()` <a id="class_discord_bot_1_1_c_channel_1a5c6ff1f1ecea7fcc509638a4a271e9ef"></a>

# class `DiscordBot::CCommandContext` <a id="class_discord_bot_1_1_c_command_context"></a>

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

#### `public Message `[`Msg`](#class_discord_bot_1_1_c_command_context_1a2e554e28998db03bd0e3736494b2e181) <a id="class_discord_bot_1_1_c_command_context_1a2e554e28998db03bd0e3736494b2e181"></a>

Message wich contains the command.

#### `public std::string `[`Command`](#class_discord_bot_1_1_c_command_context_1ab0075b1898cc6d3328e15e4fe799eced) <a id="class_discord_bot_1_1_c_command_context_1ab0075b1898cc6d3328e15e4fe799eced"></a>

Command without prefix.

#### `public std::vector< std::string > `[`Params`](#class_discord_bot_1_1_c_command_context_1ac6de7d3726de2bd14de9e291a0364c2c) <a id="class_discord_bot_1_1_c_command_context_1ac6de7d3726de2bd14de9e291a0364c2c"></a>

Command parameters.

#### `public  `[`CCommandContext`](#class_discord_bot_1_1_c_command_context_1a7523aa165ed849976fc5f06822f3135c)`() = default` <a id="class_discord_bot_1_1_c_command_context_1a7523aa165ed849976fc5f06822f3135c"></a>

#### `public  `[`~CCommandContext`](#class_discord_bot_1_1_c_command_context_1a1a57c609810b0b93b5016d80242837d2)`() = default` <a id="class_discord_bot_1_1_c_command_context_1a1a57c609810b0b93b5016d80242837d2"></a>

# class `DiscordBot::CEmbed` <a id="class_discord_bot_1_1_c_embed"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`Title`](#class_discord_bot_1_1_c_embed_1a99d8853e5501c1119a8e6b32e2112cba) | 
`public std::string `[`Description`](#class_discord_bot_1_1_c_embed_1ad2a1a0c61221e9080d30bb9d3370ee36) | 
`public std::string `[`Type`](#class_discord_bot_1_1_c_embed_1ae0140abd4df631ee9b59dc55eb25828f) | 
`public std::string `[`URL`](#class_discord_bot_1_1_c_embed_1a3fd3feeedd45ed127dc09c67c308109a) | 
`public inline  `[`CEmbed`](#class_discord_bot_1_1_c_embed_1a4af52da6f597d87bbe45e6c94be35780)`()` | 
`public inline  `[`~CEmbed`](#class_discord_bot_1_1_c_embed_1a05c66d06b72a282f910fe2298e7663de)`()` | 

## Members

#### `public std::string `[`Title`](#class_discord_bot_1_1_c_embed_1a99d8853e5501c1119a8e6b32e2112cba) <a id="class_discord_bot_1_1_c_embed_1a99d8853e5501c1119a8e6b32e2112cba"></a>

#### `public std::string `[`Description`](#class_discord_bot_1_1_c_embed_1ad2a1a0c61221e9080d30bb9d3370ee36) <a id="class_discord_bot_1_1_c_embed_1ad2a1a0c61221e9080d30bb9d3370ee36"></a>

#### `public std::string `[`Type`](#class_discord_bot_1_1_c_embed_1ae0140abd4df631ee9b59dc55eb25828f) <a id="class_discord_bot_1_1_c_embed_1ae0140abd4df631ee9b59dc55eb25828f"></a>

#### `public std::string `[`URL`](#class_discord_bot_1_1_c_embed_1a3fd3feeedd45ed127dc09c67c308109a) <a id="class_discord_bot_1_1_c_embed_1a3fd3feeedd45ed127dc09c67c308109a"></a>

#### `public inline  `[`CEmbed`](#class_discord_bot_1_1_c_embed_1a4af52da6f597d87bbe45e6c94be35780)`()` <a id="class_discord_bot_1_1_c_embed_1a4af52da6f597d87bbe45e6c94be35780"></a>

#### `public inline  `[`~CEmbed`](#class_discord_bot_1_1_c_embed_1a05c66d06b72a282f910fe2298e7663de)`()` <a id="class_discord_bot_1_1_c_embed_1a05c66d06b72a282f910fe2298e7663de"></a>

# class `DiscordBot::CFactory` <a id="class_discord_bot_1_1_c_factory"></a>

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

#### `public inline  `[`CFactory`](#class_discord_bot_1_1_c_factory_1a92cf93d136200cab8ad5caae52a64442)`(Tuple Params)` <a id="class_discord_bot_1_1_c_factory_1a92cf93d136200cab8ad5caae52a64442"></a>

#### `public inline virtual std::shared_ptr< Base > `[`Create`](#class_discord_bot_1_1_c_factory_1afd30441f469e9e6b43288d09e8fab0c5)`()` <a id="class_discord_bot_1_1_c_factory_1afd30441f469e9e6b43288d09e8fab0c5"></a>

#### `public inline  `[`~CFactory`](#class_discord_bot_1_1_c_factory_1a4f3706d61f0cf3d991c4f491a0a7899b)`()` <a id="class_discord_bot_1_1_c_factory_1a4f3706d61f0cf3d991c4f491a0a7899b"></a>

# class `DiscordBot::CGuild` <a id="class_discord_bot_1_1_c_guild"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`ID`](#class_discord_bot_1_1_c_guild_1a48dce2b12545197d943576f73a61ceca) | 
`public std::string `[`Name`](#class_discord_bot_1_1_c_guild_1aa31c630664db9fc07facbbb5b8447771) | 
`public std::string `[`Icon`](#class_discord_bot_1_1_c_guild_1a8f9ca6988186c158af65207d7d2870f7) | 
`public GuildMember `[`Owner`](#class_discord_bot_1_1_c_guild_1abcede666d94631a460e363f0d032e81c) | 
`public std::map< std::string, GuildMember > `[`Members`](#class_discord_bot_1_1_c_guild_1a875e01cef1b5af3d7ab9df6b7ea276e8) | 
`public std::map< std::string, Channel > `[`Channels`](#class_discord_bot_1_1_c_guild_1a8952d8f2474f1ebf69b2a0f71eca149d) | 
`public std::map< std::string, Role > `[`Roles`](#class_discord_bot_1_1_c_guild_1a5a9e312a9e942d0b2498ec3d1a275f54) | 
`public inline  `[`CGuild`](#class_discord_bot_1_1_c_guild_1a8c4703425a4559ee11645ae33eaee3ce)`()` | 
`public inline  `[`~CGuild`](#class_discord_bot_1_1_c_guild_1a4e89f0422a8215ecd752abe2b4901abe)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_guild_1a48dce2b12545197d943576f73a61ceca) <a id="class_discord_bot_1_1_c_guild_1a48dce2b12545197d943576f73a61ceca"></a>

#### `public std::string `[`Name`](#class_discord_bot_1_1_c_guild_1aa31c630664db9fc07facbbb5b8447771) <a id="class_discord_bot_1_1_c_guild_1aa31c630664db9fc07facbbb5b8447771"></a>

#### `public std::string `[`Icon`](#class_discord_bot_1_1_c_guild_1a8f9ca6988186c158af65207d7d2870f7) <a id="class_discord_bot_1_1_c_guild_1a8f9ca6988186c158af65207d7d2870f7"></a>

#### `public GuildMember `[`Owner`](#class_discord_bot_1_1_c_guild_1abcede666d94631a460e363f0d032e81c) <a id="class_discord_bot_1_1_c_guild_1abcede666d94631a460e363f0d032e81c"></a>

#### `public std::map< std::string, GuildMember > `[`Members`](#class_discord_bot_1_1_c_guild_1a875e01cef1b5af3d7ab9df6b7ea276e8) <a id="class_discord_bot_1_1_c_guild_1a875e01cef1b5af3d7ab9df6b7ea276e8"></a>

#### `public std::map< std::string, Channel > `[`Channels`](#class_discord_bot_1_1_c_guild_1a8952d8f2474f1ebf69b2a0f71eca149d) <a id="class_discord_bot_1_1_c_guild_1a8952d8f2474f1ebf69b2a0f71eca149d"></a>

#### `public std::map< std::string, Role > `[`Roles`](#class_discord_bot_1_1_c_guild_1a5a9e312a9e942d0b2498ec3d1a275f54) <a id="class_discord_bot_1_1_c_guild_1a5a9e312a9e942d0b2498ec3d1a275f54"></a>

#### `public inline  `[`CGuild`](#class_discord_bot_1_1_c_guild_1a8c4703425a4559ee11645ae33eaee3ce)`()` <a id="class_discord_bot_1_1_c_guild_1a8c4703425a4559ee11645ae33eaee3ce"></a>

#### `public inline  `[`~CGuild`](#class_discord_bot_1_1_c_guild_1a4e89f0422a8215ecd752abe2b4901abe)`()` <a id="class_discord_bot_1_1_c_guild_1a4e89f0422a8215ecd752abe2b4901abe"></a>

# class `DiscordBot::CGuildMember` <a id="class_discord_bot_1_1_c_guild_member"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public User `[`UserRef`](#class_discord_bot_1_1_c_guild_member_1a57b426c7d9221fa30639bfd545c30cba) | 
`public std::string `[`Nick`](#class_discord_bot_1_1_c_guild_member_1a80c3a1a54ed9ab0393922c184aa6909f) | 
`public std::vector< Role > `[`Roles`](#class_discord_bot_1_1_c_guild_member_1a7d15bebf08df124460df36a211f1fd0c) | 
`public std::string `[`JoinedAt`](#class_discord_bot_1_1_c_guild_member_1a9214e8c39fa68b081acfc367e31ed737) | 
`public std::string `[`PremiumSince`](#class_discord_bot_1_1_c_guild_member_1aa73e0f2b377b65bd1d8c553e0d1b75ee) | 
`public bool `[`Deaf`](#class_discord_bot_1_1_c_guild_member_1afc621f1e48a18317adf0f5c94aa2a379) | 
`public bool `[`Mute`](#class_discord_bot_1_1_c_guild_member_1a88f397ae428b5fc4a2a4681df5f80c78) | 
`public VoiceState `[`State`](#class_discord_bot_1_1_c_guild_member_1a88cb6c1b62aeaea8ca67dfa486588c1e) | 
`public inline  `[`CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a31238936fedb23208a7275116eddb9ff)`()` | 
`public inline  `[`~CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a23f403be50a7aa70c5240e81d3602334)`()` | 

## Members

#### `public User `[`UserRef`](#class_discord_bot_1_1_c_guild_member_1a57b426c7d9221fa30639bfd545c30cba) <a id="class_discord_bot_1_1_c_guild_member_1a57b426c7d9221fa30639bfd545c30cba"></a>

#### `public std::string `[`Nick`](#class_discord_bot_1_1_c_guild_member_1a80c3a1a54ed9ab0393922c184aa6909f) <a id="class_discord_bot_1_1_c_guild_member_1a80c3a1a54ed9ab0393922c184aa6909f"></a>

#### `public std::vector< Role > `[`Roles`](#class_discord_bot_1_1_c_guild_member_1a7d15bebf08df124460df36a211f1fd0c) <a id="class_discord_bot_1_1_c_guild_member_1a7d15bebf08df124460df36a211f1fd0c"></a>

#### `public std::string `[`JoinedAt`](#class_discord_bot_1_1_c_guild_member_1a9214e8c39fa68b081acfc367e31ed737) <a id="class_discord_bot_1_1_c_guild_member_1a9214e8c39fa68b081acfc367e31ed737"></a>

#### `public std::string `[`PremiumSince`](#class_discord_bot_1_1_c_guild_member_1aa73e0f2b377b65bd1d8c553e0d1b75ee) <a id="class_discord_bot_1_1_c_guild_member_1aa73e0f2b377b65bd1d8c553e0d1b75ee"></a>

#### `public bool `[`Deaf`](#class_discord_bot_1_1_c_guild_member_1afc621f1e48a18317adf0f5c94aa2a379) <a id="class_discord_bot_1_1_c_guild_member_1afc621f1e48a18317adf0f5c94aa2a379"></a>

#### `public bool `[`Mute`](#class_discord_bot_1_1_c_guild_member_1a88f397ae428b5fc4a2a4681df5f80c78) <a id="class_discord_bot_1_1_c_guild_member_1a88f397ae428b5fc4a2a4681df5f80c78"></a>

#### `public VoiceState `[`State`](#class_discord_bot_1_1_c_guild_member_1a88cb6c1b62aeaea8ca67dfa486588c1e) <a id="class_discord_bot_1_1_c_guild_member_1a88cb6c1b62aeaea8ca67dfa486588c1e"></a>

#### `public inline  `[`CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a31238936fedb23208a7275116eddb9ff)`()` <a id="class_discord_bot_1_1_c_guild_member_1a31238936fedb23208a7275116eddb9ff"></a>

#### `public inline  `[`~CGuildMember`](#class_discord_bot_1_1_c_guild_member_1a23f403be50a7aa70c5240e81d3602334)`()` <a id="class_discord_bot_1_1_c_guild_member_1a23f403be50a7aa70c5240e81d3602334"></a>

# class `DiscordBot::CMessage` <a id="class_discord_bot_1_1_c_message"></a>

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
`public inline  `[`CMessage`](#class_discord_bot_1_1_c_message_1a55fd3fbfdfe4afd71e33b9f90affedfe)`()` | 
`public inline  `[`~CMessage`](#class_discord_bot_1_1_c_message_1aec198de03a27cfc7e002a500e57dfeaa)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_message_1a7a53bb31a9e5b4fd909180029da04635) <a id="class_discord_bot_1_1_c_message_1a7a53bb31a9e5b4fd909180029da04635"></a>

#### `public Channel `[`ChannelRef`](#class_discord_bot_1_1_c_message_1a8e26146cfc81b9d94346fa57aded3da3) <a id="class_discord_bot_1_1_c_message_1a8e26146cfc81b9d94346fa57aded3da3"></a>

Could contain a dummy channel if this is a dm. Only the id field is filled.

#### `public Guild `[`GuildRef`](#class_discord_bot_1_1_c_message_1a9e56f2ac122f8e85bfdfa3ec0cb41cdf) <a id="class_discord_bot_1_1_c_message_1a9e56f2ac122f8e85bfdfa3ec0cb41cdf"></a>

#### `public User `[`Author`](#class_discord_bot_1_1_c_message_1a478712162f52c1fd8eaceb34d37a7df4) <a id="class_discord_bot_1_1_c_message_1a478712162f52c1fd8eaceb34d37a7df4"></a>

#### `public GuildMember `[`Member`](#class_discord_bot_1_1_c_message_1ae307f3d66e300f416fe900babcac02fe) <a id="class_discord_bot_1_1_c_message_1ae307f3d66e300f416fe900babcac02fe"></a>

#### `public std::string `[`Content`](#class_discord_bot_1_1_c_message_1a9d8b5b19b2f2681bf667c12dded99408) <a id="class_discord_bot_1_1_c_message_1a9d8b5b19b2f2681bf667c12dded99408"></a>

#### `public std::string `[`Timestamp`](#class_discord_bot_1_1_c_message_1aaef6e26d58cd5a2f6b022871c593c9c7) <a id="class_discord_bot_1_1_c_message_1aaef6e26d58cd5a2f6b022871c593c9c7"></a>

#### `public std::string `[`EditedTimestamp`](#class_discord_bot_1_1_c_message_1a4a9a0e4a4225f8be7beecaab3fdb4da9) <a id="class_discord_bot_1_1_c_message_1a4a9a0e4a4225f8be7beecaab3fdb4da9"></a>

#### `public bool `[`Mention`](#class_discord_bot_1_1_c_message_1aba8b8ad64a7290aad1cddec122ef0c8c) <a id="class_discord_bot_1_1_c_message_1aba8b8ad64a7290aad1cddec122ef0c8c"></a>

#### `public std::vector< GuildMember > `[`Mentions`](#class_discord_bot_1_1_c_message_1ad48c8b4044df3f989ef93fd6fa4bf7f9) <a id="class_discord_bot_1_1_c_message_1ad48c8b4044df3f989ef93fd6fa4bf7f9"></a>

Could contains dummy Guild Members if this is a dm. Only the UserRef field is filled.

#### `public inline  `[`CMessage`](#class_discord_bot_1_1_c_message_1a55fd3fbfdfe4afd71e33b9f90affedfe)`()` <a id="class_discord_bot_1_1_c_message_1a55fd3fbfdfe4afd71e33b9f90affedfe"></a>

#### `public inline  `[`~CMessage`](#class_discord_bot_1_1_c_message_1aec198de03a27cfc7e002a500e57dfeaa)`()` <a id="class_discord_bot_1_1_c_message_1aec198de03a27cfc7e002a500e57dfeaa"></a>

# class `DiscordBot::CParty` <a id="class_discord_bot_1_1_c_party"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`ID`](#class_discord_bot_1_1_c_party_1a6a48d8f34f99d3a86764b9f2dd78af43) | 
`public std::vector< int > `[`Size`](#class_discord_bot_1_1_c_party_1a55e48b0b3c474ceff0e1e671e87d4ec3) | 
`public inline  `[`CParty`](#class_discord_bot_1_1_c_party_1a1ecb25b65ef4091d9cc8bd709faf1826)`()` | 
`public inline  `[`~CParty`](#class_discord_bot_1_1_c_party_1a49ed163734a41623e7d941ae41882439)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_party_1a6a48d8f34f99d3a86764b9f2dd78af43) <a id="class_discord_bot_1_1_c_party_1a6a48d8f34f99d3a86764b9f2dd78af43"></a>

#### `public std::vector< int > `[`Size`](#class_discord_bot_1_1_c_party_1a55e48b0b3c474ceff0e1e671e87d4ec3) <a id="class_discord_bot_1_1_c_party_1a55e48b0b3c474ceff0e1e671e87d4ec3"></a>

#### `public inline  `[`CParty`](#class_discord_bot_1_1_c_party_1a1ecb25b65ef4091d9cc8bd709faf1826)`()` <a id="class_discord_bot_1_1_c_party_1a1ecb25b65ef4091d9cc8bd709faf1826"></a>

#### `public inline  `[`~CParty`](#class_discord_bot_1_1_c_party_1a49ed163734a41623e7d941ae41882439)`()` <a id="class_discord_bot_1_1_c_party_1a49ed163734a41623e7d941ae41882439"></a>

# class `DiscordBot::CPermissionOverwrites` <a id="class_discord_bot_1_1_c_permission_overwrites"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`ID`](#class_discord_bot_1_1_c_permission_overwrites_1af52b486d85023db90aec1cad79bccfb8) | User or role id.
`public std::string `[`Type`](#class_discord_bot_1_1_c_permission_overwrites_1a5c436755c934c804e9d28fef631a6257) | role or user
`public Permission `[`Allow`](#class_discord_bot_1_1_c_permission_overwrites_1aba356015bcbd86fc544be23fbe7ca08b) | 
`public Permission `[`Deny`](#class_discord_bot_1_1_c_permission_overwrites_1a741c950e4601013eb505412edc297c1d) | 
`public inline  `[`CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ad9d49a0e9b578b14b8297c6b84fa529d)`()` | 
`public inline  `[`~CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ac0da1205cbdc36ed7268e68fc5d4f5e4)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_permission_overwrites_1af52b486d85023db90aec1cad79bccfb8) <a id="class_discord_bot_1_1_c_permission_overwrites_1af52b486d85023db90aec1cad79bccfb8"></a>

User or role id.

#### `public std::string `[`Type`](#class_discord_bot_1_1_c_permission_overwrites_1a5c436755c934c804e9d28fef631a6257) <a id="class_discord_bot_1_1_c_permission_overwrites_1a5c436755c934c804e9d28fef631a6257"></a>

role or user

#### `public Permission `[`Allow`](#class_discord_bot_1_1_c_permission_overwrites_1aba356015bcbd86fc544be23fbe7ca08b) <a id="class_discord_bot_1_1_c_permission_overwrites_1aba356015bcbd86fc544be23fbe7ca08b"></a>

#### `public Permission `[`Deny`](#class_discord_bot_1_1_c_permission_overwrites_1a741c950e4601013eb505412edc297c1d) <a id="class_discord_bot_1_1_c_permission_overwrites_1a741c950e4601013eb505412edc297c1d"></a>

#### `public inline  `[`CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ad9d49a0e9b578b14b8297c6b84fa529d)`()` <a id="class_discord_bot_1_1_c_permission_overwrites_1ad9d49a0e9b578b14b8297c6b84fa529d"></a>

#### `public inline  `[`~CPermissionOverwrites`](#class_discord_bot_1_1_c_permission_overwrites_1ac0da1205cbdc36ed7268e68fc5d4f5e4)`()` <a id="class_discord_bot_1_1_c_permission_overwrites_1ac0da1205cbdc36ed7268e68fc5d4f5e4"></a>

# class `DiscordBot::CRole` <a id="class_discord_bot_1_1_c_role"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`ID`](#class_discord_bot_1_1_c_role_1a52fa7c2995d6f0e78769a6a838fad16d) | 
`public std::string `[`Name`](#class_discord_bot_1_1_c_role_1a8f2e47fbc57b222e96a46c39c611c1a9) | 
`public uint32_t `[`Color`](#class_discord_bot_1_1_c_role_1ade293282f4f7e77b7f150fbbde010fdb) | 
`public bool `[`Hoist`](#class_discord_bot_1_1_c_role_1a242dc8057b45c700150c0b3d4ea17605) | 
`public int `[`Position`](#class_discord_bot_1_1_c_role_1a3c28054c6c3d344aa36f713e3988ffd6) | 
`public Permission `[`Permissions`](#class_discord_bot_1_1_c_role_1addc33fd9ff9371c2234d995926c981fa) | 
`public bool `[`Managed`](#class_discord_bot_1_1_c_role_1a124fcceb88f0fc024d32d7857fac5bbe) | 
`public bool `[`Mentionable`](#class_discord_bot_1_1_c_role_1a06d905fc1c85e548d84c1346f4450f06) | 
`public inline  `[`CRole`](#class_discord_bot_1_1_c_role_1ad3a241f605b99182f769f1e0d13f32be)`()` | 
`public inline  `[`~CRole`](#class_discord_bot_1_1_c_role_1a7e99e053200002f3e0dc11e8955c6c4c)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_role_1a52fa7c2995d6f0e78769a6a838fad16d) <a id="class_discord_bot_1_1_c_role_1a52fa7c2995d6f0e78769a6a838fad16d"></a>

#### `public std::string `[`Name`](#class_discord_bot_1_1_c_role_1a8f2e47fbc57b222e96a46c39c611c1a9) <a id="class_discord_bot_1_1_c_role_1a8f2e47fbc57b222e96a46c39c611c1a9"></a>

#### `public uint32_t `[`Color`](#class_discord_bot_1_1_c_role_1ade293282f4f7e77b7f150fbbde010fdb) <a id="class_discord_bot_1_1_c_role_1ade293282f4f7e77b7f150fbbde010fdb"></a>

#### `public bool `[`Hoist`](#class_discord_bot_1_1_c_role_1a242dc8057b45c700150c0b3d4ea17605) <a id="class_discord_bot_1_1_c_role_1a242dc8057b45c700150c0b3d4ea17605"></a>

#### `public int `[`Position`](#class_discord_bot_1_1_c_role_1a3c28054c6c3d344aa36f713e3988ffd6) <a id="class_discord_bot_1_1_c_role_1a3c28054c6c3d344aa36f713e3988ffd6"></a>

#### `public Permission `[`Permissions`](#class_discord_bot_1_1_c_role_1addc33fd9ff9371c2234d995926c981fa) <a id="class_discord_bot_1_1_c_role_1addc33fd9ff9371c2234d995926c981fa"></a>

#### `public bool `[`Managed`](#class_discord_bot_1_1_c_role_1a124fcceb88f0fc024d32d7857fac5bbe) <a id="class_discord_bot_1_1_c_role_1a124fcceb88f0fc024d32d7857fac5bbe"></a>

#### `public bool `[`Mentionable`](#class_discord_bot_1_1_c_role_1a06d905fc1c85e548d84c1346f4450f06) <a id="class_discord_bot_1_1_c_role_1a06d905fc1c85e548d84c1346f4450f06"></a>

#### `public inline  `[`CRole`](#class_discord_bot_1_1_c_role_1ad3a241f605b99182f769f1e0d13f32be)`()` <a id="class_discord_bot_1_1_c_role_1ad3a241f605b99182f769f1e0d13f32be"></a>

#### `public inline  `[`~CRole`](#class_discord_bot_1_1_c_role_1a7e99e053200002f3e0dc11e8955c6c4c)`()` <a id="class_discord_bot_1_1_c_role_1a7e99e053200002f3e0dc11e8955c6c4c"></a>

# class `DiscordBot::CSecrets` <a id="class_discord_bot_1_1_c_secrets"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`Join`](#class_discord_bot_1_1_c_secrets_1afe293e1423d24e9c4ed3dffe5e128d3e) | 
`public std::string `[`Spectate`](#class_discord_bot_1_1_c_secrets_1a46a499e8f229039e3e9a9a70a9901019) | 
`public std::string `[`Match`](#class_discord_bot_1_1_c_secrets_1abcc4c84cfd8baead43f3af90869ef585) | 
`public inline  `[`CSecrets`](#class_discord_bot_1_1_c_secrets_1acac892fa968d5ce8bebd3843e35d985c)`()` | 
`public inline  `[`~CSecrets`](#class_discord_bot_1_1_c_secrets_1afe514bbbbd2232eda8abbf21ea930371)`()` | 

## Members

#### `public std::string `[`Join`](#class_discord_bot_1_1_c_secrets_1afe293e1423d24e9c4ed3dffe5e128d3e) <a id="class_discord_bot_1_1_c_secrets_1afe293e1423d24e9c4ed3dffe5e128d3e"></a>

#### `public std::string `[`Spectate`](#class_discord_bot_1_1_c_secrets_1a46a499e8f229039e3e9a9a70a9901019) <a id="class_discord_bot_1_1_c_secrets_1a46a499e8f229039e3e9a9a70a9901019"></a>

#### `public std::string `[`Match`](#class_discord_bot_1_1_c_secrets_1abcc4c84cfd8baead43f3af90869ef585) <a id="class_discord_bot_1_1_c_secrets_1abcc4c84cfd8baead43f3af90869ef585"></a>

#### `public inline  `[`CSecrets`](#class_discord_bot_1_1_c_secrets_1acac892fa968d5ce8bebd3843e35d985c)`()` <a id="class_discord_bot_1_1_c_secrets_1acac892fa968d5ce8bebd3843e35d985c"></a>

#### `public inline  `[`~CSecrets`](#class_discord_bot_1_1_c_secrets_1afe514bbbbd2232eda8abbf21ea930371)`()` <a id="class_discord_bot_1_1_c_secrets_1afe514bbbbd2232eda8abbf21ea930371"></a>

# class `DiscordBot::CSongInfo` <a id="class_discord_bot_1_1_c_song_info"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`Name`](#class_discord_bot_1_1_c_song_info_1a4ab50f3381ca385501e9a14e9bb0b790) | 
`public std::string `[`Path`](#class_discord_bot_1_1_c_song_info_1a4d3c329eb14587b7892b776db4803d09) | 
`public std::string `[`Duration`](#class_discord_bot_1_1_c_song_info_1a0ae9799c8f2fe49c3961e0905815b455) | 
`public inline  `[`CSongInfo`](#class_discord_bot_1_1_c_song_info_1aeeb154c69ac1221791a723c63010f9c1)`()` | 
`public inline virtual  `[`~CSongInfo`](#class_discord_bot_1_1_c_song_info_1a25ad885220fd5df172eb71b6ee809f9a)`()` | 

## Members

#### `public std::string `[`Name`](#class_discord_bot_1_1_c_song_info_1a4ab50f3381ca385501e9a14e9bb0b790) <a id="class_discord_bot_1_1_c_song_info_1a4ab50f3381ca385501e9a14e9bb0b790"></a>

#### `public std::string `[`Path`](#class_discord_bot_1_1_c_song_info_1a4d3c329eb14587b7892b776db4803d09) <a id="class_discord_bot_1_1_c_song_info_1a4d3c329eb14587b7892b776db4803d09"></a>

#### `public std::string `[`Duration`](#class_discord_bot_1_1_c_song_info_1a0ae9799c8f2fe49c3961e0905815b455) <a id="class_discord_bot_1_1_c_song_info_1a0ae9799c8f2fe49c3961e0905815b455"></a>

#### `public inline  `[`CSongInfo`](#class_discord_bot_1_1_c_song_info_1aeeb154c69ac1221791a723c63010f9c1)`()` <a id="class_discord_bot_1_1_c_song_info_1aeeb154c69ac1221791a723c63010f9c1"></a>

#### `public inline virtual  `[`~CSongInfo`](#class_discord_bot_1_1_c_song_info_1a25ad885220fd5df172eb71b6ee809f9a)`()` <a id="class_discord_bot_1_1_c_song_info_1a25ad885220fd5df172eb71b6ee809f9a"></a>

# class `DiscordBot::CUser` <a id="class_discord_bot_1_1_c_user"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`ID`](#class_discord_bot_1_1_c_user_1a5952df82c18d116343d302c3aea715a0) | 
`public std::string `[`Username`](#class_discord_bot_1_1_c_user_1a1139160066cbbb8360788a3fb2080efa) | 
`public std::string `[`Discriminator`](#class_discord_bot_1_1_c_user_1a447cbb88ae3cd755a55d296abd39d8d0) | 
`public std::string `[`Avatar`](#class_discord_bot_1_1_c_user_1a0103b9fd4524e4cb5e7539a9355d7547) | 
`public bool `[`Bot`](#class_discord_bot_1_1_c_user_1a6f238117c633bd5ea92261c4664b17b0) | 
`public bool `[`System`](#class_discord_bot_1_1_c_user_1aa349dfb0de5fd764ab40c10cf28489ce) | 
`public bool `[`MFAEnabled`](#class_discord_bot_1_1_c_user_1ae223e7c22e47d623b29102d153d4e4e0) | 
`public std::string `[`Locale`](#class_discord_bot_1_1_c_user_1ae3c454dfc0dc20862672536c752d7557) | 
`public bool `[`Verified`](#class_discord_bot_1_1_c_user_1aff1d1da1fbcdb2a7cdd790cb35b68e77) | 
`public std::string `[`Email`](#class_discord_bot_1_1_c_user_1a15414b6513a3821e0b0d1dc6f1433bb4) | 
`public UserFlags `[`Flags`](#class_discord_bot_1_1_c_user_1a7b984248ace5c45ddc234b48193f1c54) | 
`public PremiumTypes `[`PremiumType`](#class_discord_bot_1_1_c_user_1a8ec5a1e09a2af5464d63dbca27768141) | 
`public UserFlags `[`PublicFlags`](#class_discord_bot_1_1_c_user_1ad7ae7b4b87416dfa408c1bc9ec008981) | 
`public Activity `[`Game`](#class_discord_bot_1_1_c_user_1adda165d06ca055c9a2992beab9d016dd) | 
`public OnlineState `[`State`](#class_discord_bot_1_1_c_user_1a4c135c96d1f84f60feda06da57180433) | 
`public OnlineState `[`Desktop`](#class_discord_bot_1_1_c_user_1a4c312a1772ff982708145058180dcdd2) | 
`public OnlineState `[`Mobile`](#class_discord_bot_1_1_c_user_1ae50b239438dd87f97d5b9d9d0e06db9a) | 
`public OnlineState `[`Web`](#class_discord_bot_1_1_c_user_1aa38b340c2d2b12b356f61dd21729ed7b) | 
`public std::vector< Activity > `[`Activities`](#class_discord_bot_1_1_c_user_1a88a6bb97ccc35cdbcdbfa09478562c82) | 
`public inline  `[`CUser`](#class_discord_bot_1_1_c_user_1a43eb10cf753d91feb8088424cc063a62)`()` | 
`public inline  `[`~CUser`](#class_discord_bot_1_1_c_user_1abe219ea84f96bb36e5e3106f8427c25f)`()` | 

## Members

#### `public std::string `[`ID`](#class_discord_bot_1_1_c_user_1a5952df82c18d116343d302c3aea715a0) <a id="class_discord_bot_1_1_c_user_1a5952df82c18d116343d302c3aea715a0"></a>

#### `public std::string `[`Username`](#class_discord_bot_1_1_c_user_1a1139160066cbbb8360788a3fb2080efa) <a id="class_discord_bot_1_1_c_user_1a1139160066cbbb8360788a3fb2080efa"></a>

#### `public std::string `[`Discriminator`](#class_discord_bot_1_1_c_user_1a447cbb88ae3cd755a55d296abd39d8d0) <a id="class_discord_bot_1_1_c_user_1a447cbb88ae3cd755a55d296abd39d8d0"></a>

#### `public std::string `[`Avatar`](#class_discord_bot_1_1_c_user_1a0103b9fd4524e4cb5e7539a9355d7547) <a id="class_discord_bot_1_1_c_user_1a0103b9fd4524e4cb5e7539a9355d7547"></a>

#### `public bool `[`Bot`](#class_discord_bot_1_1_c_user_1a6f238117c633bd5ea92261c4664b17b0) <a id="class_discord_bot_1_1_c_user_1a6f238117c633bd5ea92261c4664b17b0"></a>

#### `public bool `[`System`](#class_discord_bot_1_1_c_user_1aa349dfb0de5fd764ab40c10cf28489ce) <a id="class_discord_bot_1_1_c_user_1aa349dfb0de5fd764ab40c10cf28489ce"></a>

#### `public bool `[`MFAEnabled`](#class_discord_bot_1_1_c_user_1ae223e7c22e47d623b29102d153d4e4e0) <a id="class_discord_bot_1_1_c_user_1ae223e7c22e47d623b29102d153d4e4e0"></a>

#### `public std::string `[`Locale`](#class_discord_bot_1_1_c_user_1ae3c454dfc0dc20862672536c752d7557) <a id="class_discord_bot_1_1_c_user_1ae3c454dfc0dc20862672536c752d7557"></a>

#### `public bool `[`Verified`](#class_discord_bot_1_1_c_user_1aff1d1da1fbcdb2a7cdd790cb35b68e77) <a id="class_discord_bot_1_1_c_user_1aff1d1da1fbcdb2a7cdd790cb35b68e77"></a>

#### `public std::string `[`Email`](#class_discord_bot_1_1_c_user_1a15414b6513a3821e0b0d1dc6f1433bb4) <a id="class_discord_bot_1_1_c_user_1a15414b6513a3821e0b0d1dc6f1433bb4"></a>

#### `public UserFlags `[`Flags`](#class_discord_bot_1_1_c_user_1a7b984248ace5c45ddc234b48193f1c54) <a id="class_discord_bot_1_1_c_user_1a7b984248ace5c45ddc234b48193f1c54"></a>

#### `public PremiumTypes `[`PremiumType`](#class_discord_bot_1_1_c_user_1a8ec5a1e09a2af5464d63dbca27768141) <a id="class_discord_bot_1_1_c_user_1a8ec5a1e09a2af5464d63dbca27768141"></a>

#### `public UserFlags `[`PublicFlags`](#class_discord_bot_1_1_c_user_1ad7ae7b4b87416dfa408c1bc9ec008981) <a id="class_discord_bot_1_1_c_user_1ad7ae7b4b87416dfa408c1bc9ec008981"></a>

#### `public Activity `[`Game`](#class_discord_bot_1_1_c_user_1adda165d06ca055c9a2992beab9d016dd) <a id="class_discord_bot_1_1_c_user_1adda165d06ca055c9a2992beab9d016dd"></a>

#### `public OnlineState `[`State`](#class_discord_bot_1_1_c_user_1a4c135c96d1f84f60feda06da57180433) <a id="class_discord_bot_1_1_c_user_1a4c135c96d1f84f60feda06da57180433"></a>

#### `public OnlineState `[`Desktop`](#class_discord_bot_1_1_c_user_1a4c312a1772ff982708145058180dcdd2) <a id="class_discord_bot_1_1_c_user_1a4c312a1772ff982708145058180dcdd2"></a>

#### `public OnlineState `[`Mobile`](#class_discord_bot_1_1_c_user_1ae50b239438dd87f97d5b9d9d0e06db9a) <a id="class_discord_bot_1_1_c_user_1ae50b239438dd87f97d5b9d9d0e06db9a"></a>

#### `public OnlineState `[`Web`](#class_discord_bot_1_1_c_user_1aa38b340c2d2b12b356f61dd21729ed7b) <a id="class_discord_bot_1_1_c_user_1aa38b340c2d2b12b356f61dd21729ed7b"></a>

#### `public std::vector< Activity > `[`Activities`](#class_discord_bot_1_1_c_user_1a88a6bb97ccc35cdbcdbfa09478562c82) <a id="class_discord_bot_1_1_c_user_1a88a6bb97ccc35cdbcdbfa09478562c82"></a>

#### `public inline  `[`CUser`](#class_discord_bot_1_1_c_user_1a43eb10cf753d91feb8088424cc063a62)`()` <a id="class_discord_bot_1_1_c_user_1a43eb10cf753d91feb8088424cc063a62"></a>

#### `public inline  `[`~CUser`](#class_discord_bot_1_1_c_user_1abe219ea84f96bb36e5e3106f8427c25f)`()` <a id="class_discord_bot_1_1_c_user_1abe219ea84f96bb36e5e3106f8427c25f"></a>

# class `DiscordBot::CVoiceState` <a id="class_discord_bot_1_1_c_voice_state"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Guild `[`GuildRef`](#class_discord_bot_1_1_c_voice_state_1a9c5365fcc6ed2138559490ebca83b361) | 
`public Channel `[`ChannelRef`](#class_discord_bot_1_1_c_voice_state_1a226f21040d7df272bfc4305a963479c2) | 
`public User `[`UserRef`](#class_discord_bot_1_1_c_voice_state_1a32809ad2a9d9a2bbc222b501f35a031e) | 
`public std::string `[`SessionID`](#class_discord_bot_1_1_c_voice_state_1a9d13a5843d4267665732e820552bb083) | 
`public bool `[`Deaf`](#class_discord_bot_1_1_c_voice_state_1a50efc71ca2aa6f58c0d21db5cd318a94) | 
`public bool `[`Mute`](#class_discord_bot_1_1_c_voice_state_1a104f83f126700fb75c22e7c789ab446c) | 
`public bool `[`SelfDeaf`](#class_discord_bot_1_1_c_voice_state_1a70bc7a5cfef1380cc23f748473a61a6f) | 
`public bool `[`SelfMute`](#class_discord_bot_1_1_c_voice_state_1afd7e32c4e8045062507d7f1f02089970) | 
`public bool `[`SelfStream`](#class_discord_bot_1_1_c_voice_state_1a7184f33d09185bac0d219d8b3d9f62a1) | 
`public bool `[`Supress`](#class_discord_bot_1_1_c_voice_state_1a03a4107d6655535c7c8028800f6a8496) | 
`public inline  `[`CVoiceState`](#class_discord_bot_1_1_c_voice_state_1a72add1f4bf4f9e4155eec27c2b54ff1b)`()` | 
`public inline  `[`~CVoiceState`](#class_discord_bot_1_1_c_voice_state_1afbd50af849359a9137e452b70901cb73)`()` | 

## Members

#### `public Guild `[`GuildRef`](#class_discord_bot_1_1_c_voice_state_1a9c5365fcc6ed2138559490ebca83b361) <a id="class_discord_bot_1_1_c_voice_state_1a9c5365fcc6ed2138559490ebca83b361"></a>

#### `public Channel `[`ChannelRef`](#class_discord_bot_1_1_c_voice_state_1a226f21040d7df272bfc4305a963479c2) <a id="class_discord_bot_1_1_c_voice_state_1a226f21040d7df272bfc4305a963479c2"></a>

#### `public User `[`UserRef`](#class_discord_bot_1_1_c_voice_state_1a32809ad2a9d9a2bbc222b501f35a031e) <a id="class_discord_bot_1_1_c_voice_state_1a32809ad2a9d9a2bbc222b501f35a031e"></a>

#### `public std::string `[`SessionID`](#class_discord_bot_1_1_c_voice_state_1a9d13a5843d4267665732e820552bb083) <a id="class_discord_bot_1_1_c_voice_state_1a9d13a5843d4267665732e820552bb083"></a>

#### `public bool `[`Deaf`](#class_discord_bot_1_1_c_voice_state_1a50efc71ca2aa6f58c0d21db5cd318a94) <a id="class_discord_bot_1_1_c_voice_state_1a50efc71ca2aa6f58c0d21db5cd318a94"></a>

#### `public bool `[`Mute`](#class_discord_bot_1_1_c_voice_state_1a104f83f126700fb75c22e7c789ab446c) <a id="class_discord_bot_1_1_c_voice_state_1a104f83f126700fb75c22e7c789ab446c"></a>

#### `public bool `[`SelfDeaf`](#class_discord_bot_1_1_c_voice_state_1a70bc7a5cfef1380cc23f748473a61a6f) <a id="class_discord_bot_1_1_c_voice_state_1a70bc7a5cfef1380cc23f748473a61a6f"></a>

#### `public bool `[`SelfMute`](#class_discord_bot_1_1_c_voice_state_1afd7e32c4e8045062507d7f1f02089970) <a id="class_discord_bot_1_1_c_voice_state_1afd7e32c4e8045062507d7f1f02089970"></a>

#### `public bool `[`SelfStream`](#class_discord_bot_1_1_c_voice_state_1a7184f33d09185bac0d219d8b3d9f62a1) <a id="class_discord_bot_1_1_c_voice_state_1a7184f33d09185bac0d219d8b3d9f62a1"></a>

#### `public bool `[`Supress`](#class_discord_bot_1_1_c_voice_state_1a03a4107d6655535c7c8028800f6a8496) <a id="class_discord_bot_1_1_c_voice_state_1a03a4107d6655535c7c8028800f6a8496"></a>

#### `public inline  `[`CVoiceState`](#class_discord_bot_1_1_c_voice_state_1a72add1f4bf4f9e4155eec27c2b54ff1b)`()` <a id="class_discord_bot_1_1_c_voice_state_1a72add1f4bf4f9e4155eec27c2b54ff1b"></a>

#### `public inline  `[`~CVoiceState`](#class_discord_bot_1_1_c_voice_state_1afbd50af849359a9137e452b70901cb73)`()` <a id="class_discord_bot_1_1_c_voice_state_1afbd50af849359a9137e452b70901cb73"></a>

# class `DiscordBot::IAudioSource` <a id="class_discord_bot_1_1_i_audio_source"></a>

Interface for voice connections.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a7f978062ea568cacd1d7f5472a0eb06c)`()` | 
`public uint32_t `[`OnRead`](#class_discord_bot_1_1_i_audio_source_1aa7ae436ff71e9fda2565bc890d025695)`(uint16_t * Buf,uint32_t Samples)` | Called if more audio data is needed.
`public inline  `[`~IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a8097fb79fcbf074d78da475261db54d5)`()` | 

## Members

#### `public inline  `[`IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a7f978062ea568cacd1d7f5472a0eb06c)`()` <a id="class_discord_bot_1_1_i_audio_source_1a7f978062ea568cacd1d7f5472a0eb06c"></a>

#### `public uint32_t `[`OnRead`](#class_discord_bot_1_1_i_audio_source_1aa7ae436ff71e9fda2565bc890d025695)`(uint16_t * Buf,uint32_t Samples)` <a id="class_discord_bot_1_1_i_audio_source_1aa7ae436ff71e9fda2565bc890d025695"></a>

Called if more audio data is needed.

#### Parameters
* `Buf` Buffer to fill. 

* `Samples` Samples per channel. The complete buffer size if Samples * Channelcount. The channel count used by this library is 2.

The audio samplerate must 48000 Hz and stereo.

#### Returns
Must return the filled samples. If the return value is smaller than the Samples parameter, the playback is stopped after sending.

#### `public inline  `[`~IAudioSource`](#class_discord_bot_1_1_i_audio_source_1a8097fb79fcbf074d78da475261db54d5)`()` <a id="class_discord_bot_1_1_i_audio_source_1a8097fb79fcbf074d78da475261db54d5"></a>

# class `DiscordBot::ICommand` <a id="class_discord_bot_1_1_i_command"></a>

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

#### `public  `[`ICommand`](#class_discord_bot_1_1_i_command_1ab194da594d22a02612dfe4cb56c32e9f)`() = default` <a id="class_discord_bot_1_1_i_command_1ab194da594d22a02612dfe4cb56c32e9f"></a>

#### `public void `[`OnExecute`](#class_discord_bot_1_1_i_command_1a217e8f34caf31e2ca3877903b87d0915)`(CommandContext Context)` <a id="class_discord_bot_1_1_i_command_1a217e8f34caf31e2ca3877903b87d0915"></a>

Called by the controller if a command with is associated with this instance, is called.

#### `public virtual  `[`~ICommand`](#class_discord_bot_1_1_i_command_1a11307ced4250c78249e788d48deb790c)`() = default` <a id="class_discord_bot_1_1_i_command_1a11307ced4250c78249e788d48deb790c"></a>

#### `protected void `[`RegisterCommandHandler`](#class_discord_bot_1_1_i_command_1ad1680c51ba532da704fd0b37d3fd8763)`(const std::string & Cmd,OnExecuteCommand call)` <a id="class_discord_bot_1_1_i_command_1ad1680c51ba532da704fd0b37d3fd8763"></a>

Registers a new command handler function.

#### Parameters
* `cmd` Command name. 

* `call` Method to call.

#### `typedef `[`OnExecuteCommand`](#class_discord_bot_1_1_i_command_1a18473ed2cf60dcd77cf85375d7fe8ce1) <a id="class_discord_bot_1_1_i_command_1a18473ed2cf60dcd77cf85375d7fe8ce1"></a>

# class `DiscordBot::ICommandsConfig` <a id="class_discord_bot_1_1_i_commands_config"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a01435626b2e5a3cf719883e68ad0d52a)`()` | 
`public void `[`AddRoles`](#class_discord_bot_1_1_i_commands_config_1a79bb8f6b899d2b5b5ed68f60c2140ad3)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` | Adds roles to a given command for a given server.
`public std::vector< std::string > `[`GetRoles`](#class_discord_bot_1_1_i_commands_config_1a26d901aeb0cd2085d83aad5b26a71b23)`(const std::string & Guild,const std::string & Command)` | #### Returns
`public void `[`DeleteCommand`](#class_discord_bot_1_1_i_commands_config_1a68eaaee98f255a3dd8227e11a849a0d0)`(const std::string & Guild,const std::string & Command)` | Deletes the config for a given command on a given server.
`public void `[`RemoveRoles`](#class_discord_bot_1_1_i_commands_config_1a51861e9a49b8da171143dd84a2728b7d)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` | Removes given roles of a command.
`public inline virtual  `[`~ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a4a74d3e3a5c78d88041ffb7e626460fc)`()` | 

## Members

#### `public inline  `[`ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a01435626b2e5a3cf719883e68ad0d52a)`()` <a id="class_discord_bot_1_1_i_commands_config_1a01435626b2e5a3cf719883e68ad0d52a"></a>

#### `public void `[`AddRoles`](#class_discord_bot_1_1_i_commands_config_1a79bb8f6b899d2b5b5ed68f60c2140ad3)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` <a id="class_discord_bot_1_1_i_commands_config_1a79bb8f6b899d2b5b5ed68f60c2140ad3"></a>

Adds roles to a given command for a given server.

#### Parameters
* `Guild` Server to save the config for. 

* `Command` Command name. e.g. 'h' 

* `Roles` List of roles to apply to the command. Only users with these roles can access the command.

#### `public std::vector< std::string > `[`GetRoles`](#class_discord_bot_1_1_i_commands_config_1a26d901aeb0cd2085d83aad5b26a71b23)`(const std::string & Guild,const std::string & Command)` <a id="class_discord_bot_1_1_i_commands_config_1a26d901aeb0cd2085d83aad5b26a71b23"></a>

#### Returns
Returns a list of a command for a given guild.

#### `public void `[`DeleteCommand`](#class_discord_bot_1_1_i_commands_config_1a68eaaee98f255a3dd8227e11a849a0d0)`(const std::string & Guild,const std::string & Command)` <a id="class_discord_bot_1_1_i_commands_config_1a68eaaee98f255a3dd8227e11a849a0d0"></a>

Deletes the config for a given command on a given server.

#### `public void `[`RemoveRoles`](#class_discord_bot_1_1_i_commands_config_1a51861e9a49b8da171143dd84a2728b7d)`(const std::string & Guild,const std::string & Command,const std::vector< std::string > & Roles)` <a id="class_discord_bot_1_1_i_commands_config_1a51861e9a49b8da171143dd84a2728b7d"></a>

Removes given roles of a command.

#### `public inline virtual  `[`~ICommandsConfig`](#class_discord_bot_1_1_i_commands_config_1a4a74d3e3a5c78d88041ffb7e626460fc)`()` <a id="class_discord_bot_1_1_i_commands_config_1a4a74d3e3a5c78d88041ffb7e626460fc"></a>

# class `DiscordBot::IController` <a id="class_discord_bot_1_1_i_controller"></a>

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
`public inline virtual void `[`OnEndSpeaking`](#class_discord_bot_1_1_i_controller_1ab1898d266f6355a43d9aa6026ca0ec18)`(Guild guild)` | Called if a audio source finished playing.
`public inline virtual void `[`OnResume`](#class_discord_bot_1_1_i_controller_1adceb55f3e9f22da4a5e9446652e5ade8)`()` | Called if the client resumes the session with discord.
`public inline virtual void `[`OnDisconnect`](#class_discord_bot_1_1_i_controller_1a9fc8cbcc94f3a5b2e7c8073b2df71eb1)`()` | Called if the bot lose the connection to discord or when the bot quits.
`public inline virtual void `[`OnQuit`](#class_discord_bot_1_1_i_controller_1a1fcb192e22635e661f2a0b43ccef57cc)`()` | Called if.
`public inline std::string `[`GetPrefix`](#class_discord_bot_1_1_i_controller_1a92ba0515eb09f7b414861edddbc87298)`()` | #### Returns
`public inline CommandsConfig `[`GetCmdConfig`](#class_discord_bot_1_1_i_controller_1aad54dd7cc25e3ee9a92b0fafee55a076)`()` | #### Returns
`public inline bool `[`CommandExists`](#class_discord_bot_1_1_i_controller_1afd8fd9073c63d193969a737387e9cf12)`(const std::string & Cmd)` | 
`public inline AccessMode `[`GetAccessMode`](#class_discord_bot_1_1_i_controller_1a03e3d3cd7ab941ebf880bc1c2fb5bc22)`(const std::string & Cmd)` | 
`public std::vector< `[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` > `[`GetCommands`](#class_discord_bot_1_1_i_controller_1aef6d9735bd82ba3c012a225195663ef9)`(Guild guild,GuildMember member)` | #### Returns
`public virtual  `[`~IController`](#class_discord_bot_1_1_i_controller_1a38826f2f536f6d9f9612d3b923ad6cfc)`() = default` | 
`protected `[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client)` * `[`Client`](#class_discord_bot_1_1_i_controller_1aa9ba92b3d7e99b9c233bd5f1e7cb190f) | 
`protected std::string `[`Prefix`](#class_discord_bot_1_1_i_controller_1a54494f20ea740359fe5cb12a72096d5b) | Command prefix.
`protected CommandsConfig `[`CmdsConfig`](#class_discord_bot_1_1_i_controller_1adce3077b1680dc46caa24cbfc3811819) | Member to save and load the config for the different commands.
`protected template<>`  <br/>`inline void `[`RegisterCommand`](#class_discord_bot_1_1_i_controller_1a7997587f2ee921c49c0325dea2ce7433)`(`[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` Desc,Args ... args)` | 
`protected inline virtual void `[`OnMessage`](#class_discord_bot_1_1_i_controller_1a8ced2c48863dc1be897b389a80e9bd67)`(Message msg,bool & Handled)` | Called if a new message was sended.

## Members

#### `public  `[`IController`](#class_discord_bot_1_1_i_controller_1a2638ae1c94de5c42e51e0543a8855a12)`(`[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client)` * client)` <a id="class_discord_bot_1_1_i_controller_1a2638ae1c94de5c42e51e0543a8855a12"></a>

#### `public inline virtual void `[`OnReady`](#class_discord_bot_1_1_i_controller_1a3bd7ab597aa0d5df8d178b30664a30a3)`()` <a id="class_discord_bot_1_1_i_controller_1a3bd7ab597aa0d5df8d178b30664a30a3"></a>

Called if the handshake with discord is finished.

#### `public inline virtual void `[`OnVoiceStateUpdate`](#class_discord_bot_1_1_i_controller_1ae66eb3a255a5c34d0f4399fa02038332)`(Guild guild,GuildMember Member)` <a id="class_discord_bot_1_1_i_controller_1ae66eb3a255a5c34d0f4399fa02038332"></a>

Called if the voice state of a guild member updates. Eg. move, connect, disconnect.

#### Parameters
* `guild` Guild which contains the member 

* `Member` Member which voice states has been updated.

The GUILD_VOICE_STATES intent needs to be set to receive this event. This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMemberAdd`](#class_discord_bot_1_1_i_controller_1ab870981365c87f89d7206c205adef34e)`(Guild guild,GuildMember Member)` <a id="class_discord_bot_1_1_i_controller_1ab870981365c87f89d7206c205adef34e"></a>

Called if a guild member joins.

#### Parameters
* `guild` Guild which contains the member 

* `Member` Member which has been join.

The GUILD_MEMBERS intent needs to be set to receive this event. Also you must activate "Server Members Intent" under the bot section of your Discord Application (Website).This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMemberUpdate`](#class_discord_bot_1_1_i_controller_1a7041d80ea33596de1d2dfc05bd9adac9)`(Guild guild,GuildMember Member)` <a id="class_discord_bot_1_1_i_controller_1a7041d80ea33596de1d2dfc05bd9adac9"></a>

Called if a guild member updates. E.g. Nick, premium support, roles.

#### Parameters
* `guild` Guild which contains the member 

* `Member` Member which has been updated.

The GUILD_MEMBERS intent needs to be set to receive this event. Also you must activate "Server Members Intent" under the bot section of your Discord Application (Website).This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnMemberRemove`](#class_discord_bot_1_1_i_controller_1a7a5cf836e3fd2f2c1cd4d0e206e12a9b)`(Guild guild,GuildMember Member)` <a id="class_discord_bot_1_1_i_controller_1a7a5cf836e3fd2f2c1cd4d0e206e12a9b"></a>

Called if a guild member leaves a guild. E.g. Ban, kick, leave.

#### Parameters
* `guild` Guild which had contains the member 

* `Member` Member which leaves

The GUILD_MEMBERS Also you must activate "Server Members Intent" under the bot section of your Discord Application (Website).This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnPresenceUpdate`](#class_discord_bot_1_1_i_controller_1a38b621dd0e8a22d9765ed15667771f94)`(Guild guild,GuildMember Member)` <a id="class_discord_bot_1_1_i_controller_1a38b621dd0e8a22d9765ed15667771f94"></a>

Called if a user changes his activity state or online state.

#### Parameters
* `guild` Guild which had contains the member 

* `Member` Member which updates

The GUILD_PRESENCES intent needs to be set to receive this event. Please visit [this](https://discord.com/developers/docs/topics/gateway#privileged-intents) website to use this intent.

#### `public void `[`OnMessage`](#class_discord_bot_1_1_i_controller_1a3c2ec985bfcf6944485e7944f321ab79)`(Message msg)` <a id="class_discord_bot_1_1_i_controller_1a3c2ec985bfcf6944485e7944f321ab79"></a>

Called if a new message was sended. Process the message and call associated commands.

Integrated help command "Prefix h" or "Prefix help".

#### Parameters
* `msg` Message object. 

**See also**: [CMessage](#class_discord_bot_1_1_c_message) for more informations.

The GUILD_MESSAGES intent needs to be set to receive this event. This intent is set by default. 

**See also**: Intent

#### `public inline virtual void `[`OnEndSpeaking`](#class_discord_bot_1_1_i_controller_1ab1898d266f6355a43d9aa6026ca0ec18)`(Guild guild)` <a id="class_discord_bot_1_1_i_controller_1ab1898d266f6355a43d9aa6026ca0ec18"></a>

Called if a audio source finished playing.

#### Parameters
* `guild` Guild where the audio source finished.

#### `public inline virtual void `[`OnResume`](#class_discord_bot_1_1_i_controller_1adceb55f3e9f22da4a5e9446652e5ade8)`()` <a id="class_discord_bot_1_1_i_controller_1adceb55f3e9f22da4a5e9446652e5ade8"></a>

Called if the client resumes the session with discord.

#### `public inline virtual void `[`OnDisconnect`](#class_discord_bot_1_1_i_controller_1a9fc8cbcc94f3a5b2e7c8073b2df71eb1)`()` <a id="class_discord_bot_1_1_i_controller_1a9fc8cbcc94f3a5b2e7c8073b2df71eb1"></a>

Called if the bot lose the connection to discord or when the bot quits.

#### `public inline virtual void `[`OnQuit`](#class_discord_bot_1_1_i_controller_1a1fcb192e22635e661f2a0b43ccef57cc)`()` <a id="class_discord_bot_1_1_i_controller_1a1fcb192e22635e661f2a0b43ccef57cc"></a>

Called if.

**See also**: [IDiscordClient::Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) is called.

In some situations the Quit() method is called internally from the client. This occurs if there is a huge error.

#### `public inline std::string `[`GetPrefix`](#class_discord_bot_1_1_i_controller_1a92ba0515eb09f7b414861edddbc87298)`()` <a id="class_discord_bot_1_1_i_controller_1a92ba0515eb09f7b414861edddbc87298"></a>

#### Returns
Gets the command prefix.

#### `public inline CommandsConfig `[`GetCmdConfig`](#class_discord_bot_1_1_i_controller_1aad54dd7cc25e3ee9a92b0fafee55a076)`()` <a id="class_discord_bot_1_1_i_controller_1aad54dd7cc25e3ee9a92b0fafee55a076"></a>

#### Returns
Gets the commands config.

#### `public inline bool `[`CommandExists`](#class_discord_bot_1_1_i_controller_1afd8fd9073c63d193969a737387e9cf12)`(const std::string & Cmd)` <a id="class_discord_bot_1_1_i_controller_1afd8fd9073c63d193969a737387e9cf12"></a>

#### `public inline AccessMode `[`GetAccessMode`](#class_discord_bot_1_1_i_controller_1a03e3d3cd7ab941ebf880bc1c2fb5bc22)`(const std::string & Cmd)` <a id="class_discord_bot_1_1_i_controller_1a03e3d3cd7ab941ebf880bc1c2fb5bc22"></a>

#### `public std::vector< `[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` > `[`GetCommands`](#class_discord_bot_1_1_i_controller_1aef6d9735bd82ba3c012a225195663ef9)`(Guild guild,GuildMember member)` <a id="class_discord_bot_1_1_i_controller_1aef6d9735bd82ba3c012a225195663ef9"></a>

#### Returns
Gets all commands for a member. Only commands which the member can execute will be return.

#### `public virtual  `[`~IController`](#class_discord_bot_1_1_i_controller_1a38826f2f536f6d9f9612d3b923ad6cfc)`() = default` <a id="class_discord_bot_1_1_i_controller_1a38826f2f536f6d9f9612d3b923ad6cfc"></a>

#### `protected `[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client)` * `[`Client`](#class_discord_bot_1_1_i_controller_1aa9ba92b3d7e99b9c233bd5f1e7cb190f) <a id="class_discord_bot_1_1_i_controller_1aa9ba92b3d7e99b9c233bd5f1e7cb190f"></a>

#### `protected std::string `[`Prefix`](#class_discord_bot_1_1_i_controller_1a54494f20ea740359fe5cb12a72096d5b) <a id="class_discord_bot_1_1_i_controller_1a54494f20ea740359fe5cb12a72096d5b"></a>

Command prefix.

#### `protected CommandsConfig `[`CmdsConfig`](#class_discord_bot_1_1_i_controller_1adce3077b1680dc46caa24cbfc3811819) <a id="class_discord_bot_1_1_i_controller_1adce3077b1680dc46caa24cbfc3811819"></a>

Member to save and load the config for the different commands.

**See also**: [ICommandsConfig](#class_discord_bot_1_1_i_commands_config) for more informations

#### `protected template<>`  <br/>`inline void `[`RegisterCommand`](#class_discord_bot_1_1_i_controller_1a7997587f2ee921c49c0325dea2ce7433)`(`[`SCommandDescription`](#struct_discord_bot_1_1_s_command_description)` Desc,Args ... args)` <a id="class_discord_bot_1_1_i_controller_1a7997587f2ee921c49c0325dea2ce7433"></a>

#### `protected inline virtual void `[`OnMessage`](#class_discord_bot_1_1_i_controller_1a8ced2c48863dc1be897b389a80e9bd67)`(Message msg,bool & Handled)` <a id="class_discord_bot_1_1_i_controller_1a8ced2c48863dc1be897b389a80e9bd67"></a>

Called if a new message was sended.

#### Parameters
* `msg` Message object. 

**See also**: [CMessage](#class_discord_bot_1_1_c_message) for more informations. 

#### Parameters
* `Handled` Set to true if no command which is associated with the message should called.

# class `DiscordBot::IDiscordClient` <a id="class_discord_bot_1_1_i_discord_client"></a>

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
`public Guilds `[`GetGuilds`](#class_discord_bot_1_1_i_discord_client_1af2e18f5e98535ac93a5c7b6aa8ccb1af)`()` | #### Returns
`public Users `[`GetUsers`](#class_discord_bot_1_1_i_discord_client_1a6ec8fcb8af61eeb07e1d2c7e2bbc3e19)`()` | #### Returns
`public inline virtual  `[`~IDiscordClient`](#class_discord_bot_1_1_i_discord_client_1a8e0aaafccdbb6aa04007912a6139967e)`()` | 
`protected Controller `[`m_Controller`](#class_discord_bot_1_1_i_discord_client_1aefad0a44ac971140da71f8ef2f9306a1) | 
`protected Factory `[`m_QueueFactory`](#class_discord_bot_1_1_i_discord_client_1a9befa9ff7d23d2fe616064aef6d1f1ba) | 

## Members

#### `public inline  `[`IDiscordClient`](#class_discord_bot_1_1_i_discord_client_1af4dcaa48b418a83ff2a50c61750b676a)`()` <a id="class_discord_bot_1_1_i_discord_client_1af4dcaa48b418a83ff2a50c61750b676a"></a>

#### `public template<>`  <br/>`inline void `[`RegisterController`](#class_discord_bot_1_1_i_discord_client_1a040cc1da9bae74fcd74cab86edcd2fc2)`(Args &&... args)` <a id="class_discord_bot_1_1_i_discord_client_1a040cc1da9bae74fcd74cab86edcd2fc2"></a>

Registers a controller for this client. This controller receives all events of the client.

**See also**: [IController](#class_discord_bot_1_1_i_controller) for more informations.

#### Parameters
* `T` Derived class of [IController](#class_discord_bot_1_1_i_controller)

* `...Args` Arguments which are passed to the constructer of the controller.

#### `public template<>`  <br/>`inline void `[`RegisterMusicQueue`](#class_discord_bot_1_1_i_discord_client_1abd3b3e9d68d83e2d4fa7033e877b4626)`(Args &&... args)` <a id="class_discord_bot_1_1_i_discord_client_1abd3b3e9d68d83e2d4fa7033e877b4626"></a>

Registers a music queue template for this client. This queue type will created for each connected voice server and handles the audio.

#### Parameters
* `T` Derived class of [IMusicQueue](#class_discord_bot_1_1_i_music_queue)

* `...Args` Arguments which are passed to the constructer of the music queue.

#### `public inline Controller `[`GetCurrentController`](#class_discord_bot_1_1_i_discord_client_1aed9c1f3ebbf00027c652bbbd5f1f2d5a)`()` <a id="class_discord_bot_1_1_i_discord_client_1aed9c1f3ebbf00027c652bbbd5f1f2d5a"></a>

#### Returns
Gets the controller which is associated with the client.

#### `public void `[`SetState`](#class_discord_bot_1_1_i_discord_client_1a81aa26592690c7952c2b4f2d2258b6bd)`(OnlineState state)` <a id="class_discord_bot_1_1_i_discord_client_1a81aa26592690c7952c2b4f2d2258b6bd"></a>

Sets the online status of the bot.

#### Parameters
* `state` Online state of the bot. 

**See also**: State.

#### `public void `[`SetAFK`](#class_discord_bot_1_1_i_discord_client_1a69a03ac581d00b014e990f0278ca6362)`(bool AFK)` <a id="class_discord_bot_1_1_i_discord_client_1a69a03ac581d00b014e990f0278ca6362"></a>

Sets the bot AFK.

#### Parameters
* `AFK` True if the bot is afk.

#### `public void `[`SetActivity`](#class_discord_bot_1_1_i_discord_client_1a68402cb9321f06e728e5d8f260ce8c51)`(const std::string & Text,const std::string & URL)` <a id="class_discord_bot_1_1_i_discord_client_1a68402cb9321f06e728e5d8f260ce8c51"></a>

Sets the "Playing" status text or sets the bot in streaming mode.

#### Parameters
* `Text` The text after "Playing" 

* `URL` [Optional] A url to twitch or youtube, if this url is set the bot "Streams" on these platforms.

#### `public void `[`AddToQueue`](#class_discord_bot_1_1_i_discord_client_1a9a9277a4ce79e8e8b618a3d30f8aa1ef)`(Guild guild,SongInfo Info)` <a id="class_discord_bot_1_1_i_discord_client_1a9a9277a4ce79e8e8b618a3d30f8aa1ef"></a>

Adds a song to the music queue.

#### Parameters
* `guild` The guild which is associated with the queue. 

* `Info` Song informations.

#### `public bool `[`StartSpeaking`](#class_discord_bot_1_1_i_discord_client_1a82c7f5b7a509e4fa039fa3629e92ee74)`(Channel channel)` <a id="class_discord_bot_1_1_i_discord_client_1a82c7f5b7a509e4fa039fa3629e92ee74"></a>

Connects to the given channel and uses the queue to speak.

#### Parameters
* `channel` The voice channel to connect to.

#### Returns
Returns true if the connection succeeded.

#### `public bool `[`StartSpeaking`](#class_discord_bot_1_1_i_discord_client_1a6e06f669fdb311c7f749867e1e141f8c)`(Channel channel,AudioSource source)` <a id="class_discord_bot_1_1_i_discord_client_1a6e06f669fdb311c7f749867e1e141f8c"></a>

Connects to the given channel and uses the source to speak.

#### Parameters
* `channel` The voice channel to connect to. 

* `source` The audio source for speaking.

#### Returns
Returns true if the connection succeeded.

#### `public void `[`PauseSpeaking`](#class_discord_bot_1_1_i_discord_client_1a0534158e6645b013430306740d33f820)`(Guild guild)` <a id="class_discord_bot_1_1_i_discord_client_1a0534158e6645b013430306740d33f820"></a>

Pauses the audio source.

**See also**: [ResumeSpeaking](#class_discord_bot_1_1_i_discord_client_1ae7a5041c334af8a002a7cf74c0cd9d30) to continue streaming.

#### Parameters
* `guild` The guild to pause.

#### `public void `[`ResumeSpeaking`](#class_discord_bot_1_1_i_discord_client_1ae7a5041c334af8a002a7cf74c0cd9d30)`(Guild guild)` <a id="class_discord_bot_1_1_i_discord_client_1ae7a5041c334af8a002a7cf74c0cd9d30"></a>

Resumes the audio source.

#### Parameters
* `guild` The guild to resume.

#### `public void `[`StopSpeaking`](#class_discord_bot_1_1_i_discord_client_1ad116e7f0ea9d26dbbddc5d8734a5aa56)`(Guild guild)` <a id="class_discord_bot_1_1_i_discord_client_1ad116e7f0ea9d26dbbddc5d8734a5aa56"></a>

Stops the audio source.

#### Parameters
* `guild` The guild to stop.

#### `public void `[`RemoveSong`](#class_discord_bot_1_1_i_discord_client_1aa6baeb4247fc587157fc63d818d5d154)`(Channel channel,size_t Index)` <a id="class_discord_bot_1_1_i_discord_client_1aa6baeb4247fc587157fc63d818d5d154"></a>

Removes a song from the queue by its index.

#### `public void `[`RemoveSong`](#class_discord_bot_1_1_i_discord_client_1a984b99648d9efee75c546ecdd02bb7e5)`(Channel channel,const std::string & Name)` <a id="class_discord_bot_1_1_i_discord_client_1a984b99648d9efee75c546ecdd02bb7e5"></a>

Removes a song from the queue by its title or part of the title.

#### `public void `[`Join`](#class_discord_bot_1_1_i_discord_client_1a7c94dca38b8e6a85c55e197facf5d90b)`(Channel channel)` <a id="class_discord_bot_1_1_i_discord_client_1a7c94dca38b8e6a85c55e197facf5d90b"></a>

Joins a audio channel.

#### Parameters
* `channel` The voice channel to join.

#### `public void `[`Leave`](#class_discord_bot_1_1_i_discord_client_1a804386469586ccf5f07ecbe2081e6d10)`(Guild guild)` <a id="class_discord_bot_1_1_i_discord_client_1a804386469586ccf5f07ecbe2081e6d10"></a>

Leaves the audio channel.

#### Parameters
* `guild` The guild to leave the voice channel.

#### `public void `[`SendMessage`](#class_discord_bot_1_1_i_discord_client_1adf448d2431aa2bd81231a84f76783f39)`(Channel channel,const std::string Text,Embed embed,bool TTS)` <a id="class_discord_bot_1_1_i_discord_client_1adf448d2431aa2bd81231a84f76783f39"></a>

Sends a message to a given channel.

#### Parameters
* `channel` Text channel which will receive the message. 

* `Text` Text to send; 

* `TTS` True to enable tts.

#### `public void `[`SendMessage`](#class_discord_bot_1_1_i_discord_client_1a72e0ad357e433f61891099cced3d5feb)`(User user,const std::string Text,Embed embed,bool TTS)` <a id="class_discord_bot_1_1_i_discord_client_1a72e0ad357e433f61891099cced3d5feb"></a>

Sends a message to a given user.

#### Parameters
* `user` Userwhich will receive the message. 

* `Text` Text to send; 

* `TTS` True to enable tts.

#### `public AudioSource `[`GetAudioSource`](#class_discord_bot_1_1_i_discord_client_1af8b9bc5e74a41864df1f0097b156fd56)`(Guild guild)` <a id="class_discord_bot_1_1_i_discord_client_1af8b9bc5e74a41864df1f0097b156fd56"></a>

#### Returns
Returns the audio source for the given guild. Null if there is no audio source available.

#### `public MusicQueue `[`GetMusicQueue`](#class_discord_bot_1_1_i_discord_client_1ae793b7f726404d4847fb1e2175afea29)`(Guild guild)` <a id="class_discord_bot_1_1_i_discord_client_1ae793b7f726404d4847fb1e2175afea29"></a>

#### Returns
Returns the music queue for the given guild. Null if there is no music queue available.

#### `public bool `[`IsPlaying`](#class_discord_bot_1_1_i_discord_client_1a959ba88e7bd473b5215aaaa8fa5f3810)`(Guild guild)` <a id="class_discord_bot_1_1_i_discord_client_1a959ba88e7bd473b5215aaaa8fa5f3810"></a>

#### Returns
Returns true if a audio source is playing in the given guild.

#### `public void `[`Run`](#class_discord_bot_1_1_i_discord_client_1a691afe8d9b78ddc0fd0ab6dab7fa84b3)`()` <a id="class_discord_bot_1_1_i_discord_client_1a691afe8d9b78ddc0fd0ab6dab7fa84b3"></a>

Runs the bot. The call returns if you calls [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955).

**See also**: [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955)

#### `public void `[`Quit`](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955)`()` <a id="class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955"></a>

Quits the bot. And disconnects all voice states.

#### `public void `[`QuitAsync`](#class_discord_bot_1_1_i_discord_client_1af5aa50318eedb240da472fa49d02fe0c)`()` <a id="class_discord_bot_1_1_i_discord_client_1af5aa50318eedb240da472fa49d02fe0c"></a>

Same as [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) but as asynchronous call. Internally [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955) is called.

**See also**: [Quit()](#class_discord_bot_1_1_i_discord_client_1a77b237606fccc1afeddb1556bad6d955)

#### `public User `[`GetBotUser`](#class_discord_bot_1_1_i_discord_client_1a67ffca8f161f8959646a678aa3e228eb)`()` <a id="class_discord_bot_1_1_i_discord_client_1a67ffca8f161f8959646a678aa3e228eb"></a>

#### Returns
Gets the bot user.

#### `public Guilds `[`GetGuilds`](#class_discord_bot_1_1_i_discord_client_1af2e18f5e98535ac93a5c7b6aa8ccb1af)`()` <a id="class_discord_bot_1_1_i_discord_client_1af2e18f5e98535ac93a5c7b6aa8ccb1af"></a>

#### Returns
Gets the list of all connected servers.

#### `public Users `[`GetUsers`](#class_discord_bot_1_1_i_discord_client_1a6ec8fcb8af61eeb07e1d2c7e2bbc3e19)`()` <a id="class_discord_bot_1_1_i_discord_client_1a6ec8fcb8af61eeb07e1d2c7e2bbc3e19"></a>

#### Returns
Gets a list of all users.

#### `public inline virtual  `[`~IDiscordClient`](#class_discord_bot_1_1_i_discord_client_1a8e0aaafccdbb6aa04007912a6139967e)`()` <a id="class_discord_bot_1_1_i_discord_client_1a8e0aaafccdbb6aa04007912a6139967e"></a>

#### `protected Controller `[`m_Controller`](#class_discord_bot_1_1_i_discord_client_1aefad0a44ac971140da71f8ef2f9306a1) <a id="class_discord_bot_1_1_i_discord_client_1aefad0a44ac971140da71f8ef2f9306a1"></a>

#### `protected Factory `[`m_QueueFactory`](#class_discord_bot_1_1_i_discord_client_1a9befa9ff7d23d2fe616064aef6d1f1ba) <a id="class_discord_bot_1_1_i_discord_client_1a9befa9ff7d23d2fe616064aef6d1f1ba"></a>

# class `DiscordBot::IFactory` <a id="class_discord_bot_1_1_i_factory"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`IFactory`](#class_discord_bot_1_1_i_factory_1a86b264a34905d25188dfbcc05b4e34ea)`()` | 
`public std::shared_ptr< Base > `[`Create`](#class_discord_bot_1_1_i_factory_1a23334f77cd25b41f895303e237e1aa2c)`()` | 
`public inline  `[`~IFactory`](#class_discord_bot_1_1_i_factory_1ae6c4c7bdf6ff778b73635d1592e6c843)`()` | 

## Members

#### `public inline  `[`IFactory`](#class_discord_bot_1_1_i_factory_1a86b264a34905d25188dfbcc05b4e34ea)`()` <a id="class_discord_bot_1_1_i_factory_1a86b264a34905d25188dfbcc05b4e34ea"></a>

#### `public std::shared_ptr< Base > `[`Create`](#class_discord_bot_1_1_i_factory_1a23334f77cd25b41f895303e237e1aa2c)`()` <a id="class_discord_bot_1_1_i_factory_1a23334f77cd25b41f895303e237e1aa2c"></a>

#### `public inline  `[`~IFactory`](#class_discord_bot_1_1_i_factory_1ae6c4c7bdf6ff778b73635d1592e6c843)`()` <a id="class_discord_bot_1_1_i_factory_1ae6c4c7bdf6ff778b73635d1592e6c843"></a>

# class `DiscordBot::IMusicQueue` <a id="class_discord_bot_1_1_i_music_queue"></a>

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

#### `public inline  `[`IMusicQueue`](#class_discord_bot_1_1_i_music_queue_1aa3b772d0bb86ba8ece4eb2aef39ebe71)`()` <a id="class_discord_bot_1_1_i_music_queue_1aa3b772d0bb86ba8ece4eb2aef39ebe71"></a>

#### `public virtual void `[`AddSong`](#class_discord_bot_1_1_i_music_queue_1a2a986f305007bd1889c7f089f9311c89)`(SongInfo Info)` <a id="class_discord_bot_1_1_i_music_queue_1a2a986f305007bd1889c7f089f9311c89"></a>

Adds a song to the queue. Calls OnUpdate after the song is added. Called from the client.

#### Parameters
* `Info` The new song to insert.

#### `public virtual void `[`RemoveSong`](#class_discord_bot_1_1_i_music_queue_1ab8094ea664620c58ee44a2f6e6b49215)`(size_t Index)` <a id="class_discord_bot_1_1_i_music_queue_1ab8094ea664620c58ee44a2f6e6b49215"></a>

Removes a song at a given index. Calls OnRemove after removing the song.

#### Parameters
* `Index` The song index to remove.

#### `public virtual void `[`RemoveSong`](#class_discord_bot_1_1_i_music_queue_1a0ca9dbd15bcb24fd6a28be737c6c9845)`(std::string Name)` <a id="class_discord_bot_1_1_i_music_queue_1a0ca9dbd15bcb24fd6a28be737c6c9845"></a>

Removes a song with a given name. Calls OnRemove after removing the song.

#### Parameters
* `Name` Name or part of the name to remove.

#### `public virtual void `[`ClearQueue`](#class_discord_bot_1_1_i_music_queue_1ac04de247d8f7af6e82a97a40d80ab2c2)`()` <a id="class_discord_bot_1_1_i_music_queue_1ac04de247d8f7af6e82a97a40d80ab2c2"></a>

Called if the queue finished playing. Calls OnRemove for each element.

#### `public virtual AudioSource `[`Next`](#class_discord_bot_1_1_i_music_queue_1a700a03cb50b7e1608d766df77df07202)`()` <a id="class_discord_bot_1_1_i_music_queue_1a700a03cb50b7e1608d766df77df07202"></a>

#### Returns
Returns a audio source for the next song. If a song is not ready call Wait and return null.

#### `public bool `[`HasNext`](#class_discord_bot_1_1_i_music_queue_1a60f6524ef3e03e48c1f88d41205100bb)`()` <a id="class_discord_bot_1_1_i_music_queue_1a60f6524ef3e03e48c1f88d41205100bb"></a>

#### Returns
Returns true if there is a next song.

#### `public inline bool `[`NeedWait`](#class_discord_bot_1_1_i_music_queue_1a6ab84ffe6021fb9b3555e9f98500e463)`()` <a id="class_discord_bot_1_1_i_music_queue_1a6ab84ffe6021fb9b3555e9f98500e463"></a>

Returns true if a song is not ready.

#### `public inline void `[`SetGuildID`](#class_discord_bot_1_1_i_music_queue_1a3cbb75f8a9c443fad31929c5db914735)`(const std::string & ID)` <a id="class_discord_bot_1_1_i_music_queue_1a3cbb75f8a9c443fad31929c5db914735"></a>

#### `public inline void `[`SetOnWaitFinishCallback`](#class_discord_bot_1_1_i_music_queue_1a56b2a483858bf7cab32a630c0643600e)`(OnWaitFinish Call)` <a id="class_discord_bot_1_1_i_music_queue_1a56b2a483858bf7cab32a630c0643600e"></a>

Called by the client to the on wait finish callback.

#### `public inline virtual  `[`~IMusicQueue`](#class_discord_bot_1_1_i_music_queue_1a0493307a30be6a1e2875baca48b08208)`()` <a id="class_discord_bot_1_1_i_music_queue_1a0493307a30be6a1e2875baca48b08208"></a>

#### `protected SongInfo `[`GetSong`](#class_discord_bot_1_1_i_music_queue_1a675deb083b627931cf76d6129bf6030e)`(size_t Index)` <a id="class_discord_bot_1_1_i_music_queue_1a675deb083b627931cf76d6129bf6030e"></a>

#### Returns
Gets the song at a given index. Returns null if the index is out of bounds.

#### `protected size_t `[`GetQueueIndex`](#class_discord_bot_1_1_i_music_queue_1ac00ed9e8fca62a7e95449093fca74aaf)`()` <a id="class_discord_bot_1_1_i_music_queue_1ac00ed9e8fca62a7e95449093fca74aaf"></a>

#### Returns
Gets the current queue index.

#### `protected size_t `[`GetQueueSize`](#class_discord_bot_1_1_i_music_queue_1a8cfe9194240447bc3ae754af25061712)`()` <a id="class_discord_bot_1_1_i_music_queue_1a8cfe9194240447bc3ae754af25061712"></a>

#### Returns
Gets the current queue size.

#### `protected void `[`WaitFinished`](#class_discord_bot_1_1_i_music_queue_1ad122d557904a6b61db2c5b740bcb16bb)`()` <a id="class_discord_bot_1_1_i_music_queue_1ad122d557904a6b61db2c5b740bcb16bb"></a>

Should called after Wait, if the song becomes ready. Calls OnNext.

#### `protected void `[`WaitFailed`](#class_discord_bot_1_1_i_music_queue_1ad5241edbbd9d54fca130eb1564b4e7d7)`()` <a id="class_discord_bot_1_1_i_music_queue_1ad5241edbbd9d54fca130eb1564b4e7d7"></a>

Should called after Wait, if the song becomes not ready. Calls indirect Next.

#### `protected inline virtual void `[`OnUpdate`](#class_discord_bot_1_1_i_music_queue_1a4abec0a2e332c45adaa81fcc8d4c7a49)`(SongInfo Info,size_t Index)` <a id="class_discord_bot_1_1_i_music_queue_1a4abec0a2e332c45adaa81fcc8d4c7a49"></a>

Called after adding songs to the queue.

#### Parameters
* `Info` Song which was added. 

* `Index` Index inside the queue.

#### `protected inline virtual void `[`OnRemove`](#class_discord_bot_1_1_i_music_queue_1ae2e0b8194de947106cef4e0a91d86fb1)`(SongInfo Info,size_t Index)` <a id="class_discord_bot_1_1_i_music_queue_1ae2e0b8194de947106cef4e0a91d86fb1"></a>

Called after removing a song from the queue.

#### Parameters
* `Info` Song which was removed. 

* `Index` Old index inside the queue.

#### `protected inline virtual void `[`OnFinishPlaying`](#class_discord_bot_1_1_i_music_queue_1a9b8d03cdc79fbf9f655ff30337153bde)`(SongInfo Info)` <a id="class_discord_bot_1_1_i_music_queue_1a9b8d03cdc79fbf9f655ff30337153bde"></a>

Called if the song is finished playing.

#### Parameters
* `Info` Song which finished playing.

#### `protected AudioSource `[`OnNext`](#class_discord_bot_1_1_i_music_queue_1a8f5ed440a6f52a21a5d2272dd198553e)`(SongInfo Info)` <a id="class_discord_bot_1_1_i_music_queue_1a8f5ed440a6f52a21a5d2272dd198553e"></a>

Called by Next, if a audiosource if needed.

#### Parameters
* `Info` Song to play.

#### Returns
Returns a new audio source to play or null if the song isn't ready.

# struct `DiscordBot::SCommandDescription` <a id="struct_discord_bot_1_1_s_command_description"></a>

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

#### `public std::string `[`Cmd`](#struct_discord_bot_1_1_s_command_description_1afa8eae597f4063dac71d496dbfb2d4e3) <a id="struct_discord_bot_1_1_s_command_description_1afa8eae597f4063dac71d496dbfb2d4e3"></a>

Command name.

#### `public std::string `[`Description`](#struct_discord_bot_1_1_s_command_description_1aeb5298fbc929f846b3a6c66ef7488c73) <a id="struct_discord_bot_1_1_s_command_description_1aeb5298fbc929f846b3a6c66ef7488c73"></a>

Command description. Shows in the help dialog.

#### `public int `[`ParamCount`](#struct_discord_bot_1_1_s_command_description_1a89f94766cc7539f84ef3ee83706a701a) <a id="struct_discord_bot_1_1_s_command_description_1a89f94766cc7539f84ef3ee83706a701a"></a>

Expected parameter count.

#### `public std::string `[`ParamDelimiter`](#struct_discord_bot_1_1_s_command_description_1ac19910ef0004f879b5419a730ecc9bc7) <a id="struct_discord_bot_1_1_s_command_description_1ac19910ef0004f879b5419a730ecc9bc7"></a>

Delimiter for multiple parameters.

#### `public AccessMode `[`Mode`](#struct_discord_bot_1_1_s_command_description_1adcf9fc9d8dfd208dd64972492ac427b7) <a id="struct_discord_bot_1_1_s_command_description_1adcf9fc9d8dfd208dd64972492ac427b7"></a>

Access mode for this command. This is the default mode for a new server. The owner can access all commands.

**See also**: AccessMode

# struct `DiscordBot::CFactory::gen` <a id="struct_discord_bot_1_1_c_factory_1_1gen"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `DiscordBot::CFactory::gen< 0, S... >` <a id="struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`typedef `[`Seq`](#struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4_1a93d18f0f3c7f9a5a23cd26602002c2e0) | 

## Members

#### `typedef `[`Seq`](#struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4_1a93d18f0f3c7f9a5a23cd26602002c2e0) <a id="struct_discord_bot_1_1_c_factory_1_1gen_3_010_00_01_s_8_8_8_01_4_1a93d18f0f3c7f9a5a23cd26602002c2e0"></a>

# struct `DiscordBot::CFactory::seq` <a id="struct_discord_bot_1_1_c_factory_1_1seq"></a>

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

Generated by [Moxygen](https://sourcey.com/moxygen)